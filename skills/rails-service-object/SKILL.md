---
name: rails-service-object
description: Use when deciding where Ruby on Rails business logic belongs, or when writing, refactoring, or reviewing a service object — an operation that coordinates several models, wraps a transaction, or triggers emails, jobs, or API calls; extracting logic from a fat controller, model callback, or worker; or returning success and failure to the caller. Triggers on "service object", "extract this logic", "fat controller", "fat model", "callback hell", "interactor", "command object", "where should this code go", or any work in app/services/.
metadata:
  version: 1.0.0
---

# Rails Service Object

A playbook for putting business logic **where it can be named, tested without HTTP, and called the same way from a controller, a job, or the console.** `rails-api-endpoint` and `rails-sidekiq-job` both say "delegate the real work"; this skill is what they delegate to. Work through the steps in order; skip one only when it genuinely does not apply, and say why.

## Principles

- **One operation, one verb.** `PublishArticle`, `RefundPayment`, `InviteTeammate`: one class per business action, with a single public `call`. A class named `ArticleService` with twelve methods is a junk drawer, not an operation.
- **Explicit in, explicit out.** Keyword arguments go in. A result comes out: a success with a value, or a failure with errors. The caller never has to guess between `nil`, `false` and an exception.
- **Commit, then tell the world.** The transaction wraps database writes only. Emails, jobs and HTTP calls run after commit. Otherwise a rollback leaves an email about a record that doesn't exist, or a job starts before the row it needs is visible.
- **No HTTP inside.** No `params`, `render`, status codes or `current_user`. That is what lets a job, a rake task or the console call it.

## 0. Read the app first

```bash
ls app/services app/operations app/interactors app/commands 2>/dev/null | head
grep -rn "class .*Result\b\|Dry::Monads\|include Interactor" app lib | head -5
```

If the app already has a convention (a base class, a result type, or a gem such as `dry-monads` or `interactor`), follow it, and use this playbook for what the convention leaves open: the transaction boundary, side effects, and tests.

**Done when:** you know the app's existing service and result convention, or have confirmed there isn't one.

## 1. Decide whether it is a service at all

| The logic… | Put it in |
|---|---|
| changes one record's own state and invariants | a model method: `article.publish!` |
| coordinates several models, or a model and an external system | a service object |
| is a query reused in several places | a scope, or a query object |
| shapes output for a client | a serializer or presenter |
| normalises the record's own attributes on every save | a `before_validation` callback |

A one-line wrapper around `update!` isn't worth a class.

**Done when:** you can name the operation as a verb phrase, and it touches more than one model or an external system.

## 2. Use one result type everywhere

```ruby
# app/services/service_result.rb
class ServiceResult
  attr_reader :value, :errors

  def self.success(value = nil)
    new(value: value, errors: [])
  end

  def self.failure(errors)
    errors = Array.wrap(errors) # not Array(): Array({ field: … }) splits the hash into pairs
    raise ArgumentError, "a failure needs at least one error" if errors.empty?

    new(value: nil, errors: errors)
  end

  def initialize(value:, errors:)
    @value = value
    @errors = errors.freeze
    freeze
  end

  def success?
    errors.empty?
  end
end
```

Each error is a `{ field:, detail: }` hash. That is the shape `rails-api-endpoint` renders and `react-form` maps back onto inputs, so a failure in a service reaches the right form field with no translation layer in between.

**Done when:** every service returns a `ServiceResult`, and an expected business failure never comes back as `nil`, `false` or an exception.

## 3. Write the operation

```ruby
# app/services/publish_article.rb
class PublishArticle
  def self.call(...)
    new(...).call
  end

  def initialize(article:, publisher:)
    @article = article
    @publisher = publisher
  end

  def call
    if @article.published_at
      return ServiceResult.failure(field: :base, detail: "Article is already published")
    end

    ActiveRecord::Base.transaction do
      @article.update!(published_at: Time.current)
      ArticleEvent.create!(article: @article, actor: @publisher, action: "published")
    end

    ArticleMailer.published(@article.id).deliver_later # after commit
    ServiceResult.success(@article)
  rescue ActiveRecord::RecordInvalid => e
    ServiceResult.failure(e.record.errors.map { |err| { field: err.attribute, detail: err.full_message } })
  end
end
```

- **Expected failures return; unexpected ones raise.** "Already published" and "insufficient balance" are results. A bug or a dead database is an exception, so leave `StandardError` unrescued and let it reach your error tracker.
- **Authorization stays with the caller** (`authorize @article, :publish?` in the controller). The service enforces the business rules about *what* may happen, not *who* is asking.
- **Side effects go after the block.** If a caller might wrap your service in its own transaction, "after the block" is no longer "after commit". On Rails 7.2+, wrap the side effect in `ActiveRecord.after_all_transactions_commit { … }`. On older versions, keep the service out of outer transactions and say so in a comment.

Called from a controller:

```ruby
def publish
  authorize @article, :publish?
  result = PublishArticle.call(article: @article, publisher: current_user)

  if result.success?
    render json: ArticleSerializer.new(result.value).serializable_hash
  else
    render json: { errors: result.errors }, status: :unprocessable_entity
  end
end
```

**Done when:** the class has one public instance method, nothing in it touches `params`, `request` or `render`, and every side effect sits outside the transaction block.

## 4. Test it without HTTP

```ruby
# spec/services/publish_article_spec.rb
RSpec.describe PublishArticle do
  let(:article)   { create(:article, published_at: nil) }
  let(:publisher) { create(:user) }

  it "publishes, records the event, and emails" do
    result = nil
    expect { result = described_class.call(article: article, publisher: publisher) }
      .to change(ArticleEvent, :count).by(1)
      .and have_enqueued_mail(ArticleMailer, :published)
    expect(result).to be_success
    expect(article.reload.published_at).to be_present
  end

  it "fails without raising or emailing when already published" do
    article.update!(published_at: 1.day.ago)
    result = nil
    expect { result = described_class.call(article: article, publisher: publisher) }
      .not_to have_enqueued_mail(ArticleMailer, :published)
    expect(result).not_to be_success
    expect(result.errors).to contain_exactly(hash_including(field: :base))
  end

  it "rolls the publish back when a later write fails" do
    invalid = ArticleEvent.new.tap { |event| event.errors.add(:action, "is invalid") }
    allow(ArticleEvent).to receive(:create!).and_raise(ActiveRecord::RecordInvalid.new(invalid))

    result = described_class.call(article: article, publisher: publisher)

    expect(result).not_to be_success
    expect(article.reload.published_at).to be_nil
  end
end
```

`have_enqueued_mail` needs the `:test` Active Job adapter. Run each spec red first if you're adding behaviour, then green.

**Done when:** specs cover success, an expected failure, and a rollback, and none of them makes an HTTP request.

## Stop and ask

Check with a human before you:

- move logic out of a model callback that other code paths may rely on firing (imports, admin edits, console fixes). Moving it changes behaviour for every caller that doesn't go through the new service;
- add a gem for results (`dry-monads`) to an app that has none: it is a team-wide convention, not a local refactor;
- touch money (refunds, payouts, balances) in a service. Check the locking and idempotency rules in `rails-sidekiq-job` step 5 apply.

## Common mistakes this skill prevents

- **The junk drawer:** `ArticleService` with `create`, `publish`, `archive`, `export`… is a module of functions with no single responsibility.
- **Mixed signals:** returning `nil` here, `false` there, and raising elsewhere, so every caller writes defensive code.
- **Side effects inside the transaction:** an email for a rolled-back record, or a job that runs before commit and raises `RecordNotFound`.
- **`params` passed in:** HTTP leaks into the domain, and the service can't be called from a job or the console.
- **Services calling services calling services:** a hidden call graph. One service may orchestrate others, but it stays the only entry point the caller sees.
- **`Array(errors)`:** turns `{ field:, detail: }` into `[[:field, …], [:detail, …]]`. Use `Array.wrap`.

## Checklist before you call it done

- [ ] The existing app convention was followed, or confirmed absent.
- [ ] The logic genuinely spans models or systems; single-record logic stayed on the model.
- [ ] One class, one verb, one public `call`, with keyword arguments.
- [ ] It returns a `ServiceResult` whose errors use the `{ field:, detail: }` shape.
- [ ] The transaction wraps only DB writes, and side effects happen after commit.
- [ ] No `params`, `render`, status codes or `current_user` inside.
- [ ] Specs cover success, expected failure and rollback, without HTTP.

## Report back

Tell the human the operation's name and inputs, which failures it returns, which side effects it triggers after commit, and the spec results.
