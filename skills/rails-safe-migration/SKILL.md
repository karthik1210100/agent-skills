---
name: rails-safe-migration
description: Use when writing, changing, or reviewing a Ruby on Rails database migration — adding or removing a column, index, foreign key, or NOT NULL / check constraint, renaming or retyping a column, backfilling data, or planning a schema change that must deploy without downtime. Triggers on "migration", "add a column", "add an index", "rename column", "remove column", "backfill", "change column type", "zero-downtime", "strong_migrations", "lock timeout", or any work in db/migrate/.
metadata:
  version: 1.0.0
---

# Rails Safe Migration

A playbook for schema changes that **ship without locking a busy table or breaking the code that is still running**. A migration that takes 40 ms on your laptop can hold a lock on a 50-million-row production table for minutes, and during every deploy the *old* code runs against the *new* schema. Write every migration for both facts. The recipes are for Postgres; MySQL locks differently, so check its docs before copying one. Work through the steps in order; skip one only when it genuinely does not apply, and say why.

## Principles

- **The deploy is not atomic.** Migrations run while the previous release is still serving traffic, and a rollback runs the previous code against your new schema. Every migration must work with the code before it *and* the code after it.
- **Expand → migrate → contract.** A breaking change (rename, retype, drop) becomes several backward-compatible deploys: add the new shape, move reads, writes and data across, then remove the old shape once nothing uses it.
- **The lock is the outage.** Most `ALTER TABLE` statements take an `ACCESS EXCLUSIVE` lock. Even an instant one queues behind a long-running query, and every query after it queues behind *it*. Keep each lock short, and run with a `lock_timeout` so a blocked migration fails fast instead of freezing the app.
- **Schema and data move separately.** DDL in one migration, backfills in another (or in a job): one long transaction that rewrites rows while holding a schema lock is how a deploy takes the site down.

## 0. Read the app first

```bash
grep -E "^    (pg|mysql2|trilogy|sqlite3|strong_migrations) " Gemfile.lock   # adapter + safety gem
ls -t db/migrate | head -3            # copy the newest migration's Migration[x.y] — examples use 8.0
ls db/schema.rb db/structure.sql 2>/dev/null                              # which dump the app commits
```

If `strong_migrations` is installed, its checks run at `db:migrate` time; follow the fix it prints, and make sure its initializer sets `StrongMigrations.lock_timeout` (e.g. `10.seconds`). If it isn't installed, propose adding it (`bin/rails generate strong_migrations:install`) — it catches most of the table in step 1 mechanically. Without it, start the `up` of any migration that alters a busy table with `execute "SET lock_timeout = '10s'"`.

Then find out how many rows the table holds **in production** — ask, or check a replica or your monitoring. Row count decides which recipe is safe; your dev database tells you nothing.

**Done when:** you know the adapter, the migration version, the schema format, and roughly how big the table is in production.

## 1. Pick the recipe for each change

| Change | What goes wrong | Safe recipe |
|---|---|---|
| Add a column (nullable, or with a constant default) | Nothing on Postgres 11+ — metadata only | `add_column` as normal. A *volatile* default (`gen_random_uuid()`, `clock_timestamp()`) rewrites the table: add the column bare, backfill, then set the default. |
| Add an index | Blocks writes for the whole build | `add_index …, algorithm: :concurrently` with `disable_ddl_transaction!` |
| Add a foreign key | Locks **both** tables while it checks every row | `add_foreign_key …, validate: false`, then `validate_foreign_key` in a second migration |
| Add a check constraint | Full scan under the lock | `add_check_constraint …, validate: false`, then `validate_check_constraint` in a second migration |
| Make a column `NOT NULL` | Full scan under `ACCESS EXCLUSIVE` | A validated check constraint first, then `change_column_null` — step 3 |
| Remove a column | Running servers still name it in every `INSERT` — Active Record cached the column list at boot | Deploy `self.ignored_columns += ["col"]` first; `remove_column` in the next deploy |
| Rename a column or table | Every running server breaks the instant it lands | Expand/contract: add new, write both, backfill, read new, stop writing old, drop old |
| Change a column's type | Most type changes rewrite the table under the lock | Expand/contract through a new column. In place is safe only for widening: a larger `varchar(n)`, or `varchar` → `text`. |
| Backfill or fix data | Long transaction, row locks, replica lag | Its own migration with `disable_ddl_transaction!`, in batches — step 4 |

**Done when:** every operation in the change maps to a row of this table, and anything that needs more than one deploy is written down as *Deploy 1 / Deploy 2 / …*.

## 2. Write each migration around its recipe

A concurrent index runs outside a transaction, so it gets a migration of its own:

```ruby
class AddIndexOnOrdersCustomerId < ActiveRecord::Migration[8.0]
  disable_ddl_transaction!

  def change
    add_index :orders, :customer_id, algorithm: :concurrently
  end
end
```

A failed concurrent build leaves an `INVALID` index behind; drop it with `remove_index :orders, :customer_id, algorithm: :concurrently, if_exists: true` before you retry.

Removing a column takes two deploys:

```ruby
# Deploy 1 — the app stops reading and writing it
class Order < ApplicationRecord
  self.ignored_columns += ["legacy_status"]
end

# Deploy 2 — drop it. Giving the type keeps the migration reversible.
class RemoveLegacyStatusFromOrders < ActiveRecord::Migration[8.0]
  def change
    remove_column :orders, :legacy_status, :string
  end
end
```

**Done when:** every migration that uses `algorithm: :concurrently` declares `disable_ddl_transaction!` and holds nothing else, and every `remove_column` names its type.

## 3. Add NOT NULL without scanning under the lock

```ruby
class AddOrdersStatusNullCheck < ActiveRecord::Migration[8.0]
  def change
    add_check_constraint :orders, "status IS NOT NULL", name: "orders_status_null", validate: false
  end
end

class ValidateOrdersStatusNotNull < ActiveRecord::Migration[8.0]
  def up
    validate_check_constraint :orders, name: "orders_status_null" # scans, but reads and writes continue
    change_column_null :orders, :status, false                     # Postgres 12+ trusts the check: no scan
    remove_check_constraint :orders, name: "orders_status_null"
  end

  def down
    add_check_constraint :orders, "status IS NOT NULL", name: "orders_status_null", validate: false
    change_column_null :orders, :status, true
  end
end
```

Validation fails if any row is still `NULL`, so the backfill (step 4) ships before the second migration.

**Done when:** the column is `NOT NULL`, and no migration in the change ran a full-table check while holding `ACCESS EXCLUSIVE`.

## 4. Backfill in batches, outside the schema transaction

```ruby
class BackfillOrdersStatus < ActiveRecord::Migration[8.0]
  disable_ddl_transaction!

  # A frozen copy of the table, not the app's model
  class MigrationOrder < ActiveRecord::Base
    self.table_name = "orders"
  end

  def up
    MigrationOrder.where(status: nil).in_batches(of: 1_000) do |batch|
      batch.update_all(status: "pending")
      sleep 0.05 # room for replicas and other writers
    end
  end

  def down
    # data only: the schema migrations own their rollback
  end
end
```

- Define the model inside the migration, as above. The app's real model will gain validations, callbacks, default scopes and columns after today, and a migration that loads it breaks on someone's machine next year.
- For tens of millions of rows, move the backfill into a background job (`rails-sidekiq-job`) that can be paused, retried and watched, and keep the migration to schema only.

**Done when:** the backfill is idempotent (a second run updates zero rows) and nothing in it loads `app/models`.

## 5. Prove it runs both ways, on a local database

These commands write to whatever database the app is configured for. Check `config/database.yml` and `DATABASE_URL` point at your own machine first.

```bash
bin/rails db:migrate
bin/rails db:rollback STEP=2   # STEP = how many migrations you added
bin/rails db:migrate
git diff db/schema.rb          # or db/structure.sql
```

The schema diff should contain **only** your change. Unrelated lines (a column from another branch, a reordered dump) mean your local database has drifted; fix that rather than committing it. Then run the specs for the models you touched.

**Done when:** migrate → rollback → migrate succeeds and the schema diff is exactly the intended change.

## Stop and ask

Check with a human before you:

- run a recipe that rewrites or scans a table you know is large, or whose production size you couldn't find out;
- drop a column or table, or change a type — confirm the data is not needed and agree the deploy order;
- run any migration command against a database that isn't on your machine;
- ship a change that can't be made compatible with both the old and the new code. That needs a maintenance window, which is a product decision.

## Common mistakes this skill prevents

- `add_index` without `concurrently` on a hot table — every insert waits for the build.
- `remove_column` in the same deploy as the code change — old servers raise "column does not exist" on every insert until they restart.
- `rename_column` — instant on Postgres, and it instantly breaks every server still using the old name.
- `change_column_null false` on a big table — a full scan holding the strongest lock there is.
- A backfill inside the DDL transaction — one huge transaction, locks held for its whole run, and a deploy that times out halfway.
- An app model referenced in a migration — fine today, broken on a fresh `db:migrate` later. (Fresh databases should use `db:schema:load` anyway.)
- `remove_column :orders, :legacy_status` with no type — the rollback raises.

## Checklist before you call it done

- [ ] Adapter, migration version, schema format and production table size checked.
- [ ] Each operation uses its safe recipe; multi-deploy changes are written out as Deploy 1, Deploy 2, ….
- [ ] Migrations on busy tables run with a `lock_timeout`.
- [ ] Concurrent index migrations declare `disable_ddl_transaction!` and contain nothing else.
- [ ] Foreign keys and constraints on big tables are added `validate: false` and validated separately.
- [ ] Columns are dropped only after a deploy that ignores them.
- [ ] Backfills are batched, idempotent, outside the DDL transaction, and use a migration-local model.
- [ ] migrate → rollback → migrate passed on a local database; the schema diff is exactly the change.

## Report back

Tell the human the migrations in order, which deploy each one belongs to, which of them still locks a large table and for how long you expect, and how to roll back each step.
