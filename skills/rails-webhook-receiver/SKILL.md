---
name: rails-webhook-receiver
description: Use when building, changing, or reviewing an endpoint in Ruby on Rails that a third party calls — a payment, Git, chat, or SaaS provider POSTing webhook events. Covers signature verification, replay protection, deduplicating retried deliveries, acknowledging fast and processing in a background job, out-of-order events, and the request spec. Triggers on "webhook", "callback URL", "event notification", "verify signature", "HMAC", "Stripe/GitHub/Shopify/Razorpay webhook", "payment success callback", or any controller a provider calls.
metadata:
  version: 1.0.0
---

# Rails Webhook Receiver

A playbook for an endpoint a third party calls: **verified before it is trusted, acknowledged in milliseconds, and safe when the same event arrives twice, late, or out of order.** A webhook URL is public and can mark orders paid or grant access. Without a signature check, anyone who finds the URL can do the same. The processing half is a background job, so follow `rails-sidekiq-job` for it. Work through the steps in order; skip one only when it genuinely does not apply, and say why.

## Principles

- **Verify, then parse.** Check the signature against the raw request bytes before you read a single field. Webhooks carry no user session; the signature *is* the authentication.
- **At-least-once, any order.** Providers retry on timeouts and errors, and deliver concurrently. Every event will arrive twice someday, and `payment.failed` can land after `payment.succeeded`. Deduplicate by the provider's event id, and decide state from the source of truth rather than from arrival order.
- **Acknowledge fast, work later.** Record the event and return `2xx` inside the provider's timeout (often a few seconds); do the work in a job. A slow handler times out, the timeout triggers a retry, and the retry gives you the duplicate processing you were trying to avoid.
- **Prefer the provider's verifier.** When the provider ships one (`Stripe::Webhook.construct_event`, Shopify's and Octokit's helpers), call it. Hand-roll the HMAC only when there is no SDK, and then copy the documented scheme exactly.

## 0. Read the app first

```bash
grep -rn "webhook" config/routes.rb app/controllers | head          # an existing receiver to follow
grep -n "webhook_events\|processed_events" db/schema.rb db/structure.sql 2>/dev/null  # a dedupe table
grep -E "^    (stripe|octokit|shopify_api|razorpay) " Gemfile.lock   # the provider's SDK
```

Then, from the provider's webhook docs, write down four facts: the signature header, the exact string that is signed (the body alone, or `timestamp.body`), the algorithm and encoding (HMAC-SHA256 as hex or Base64), and the retry policy (how long it retries, and which statuses count as delivered).

**Done when:** you know whether a receiver pattern already exists, where the signing secret lives, and the provider's signature scheme as its docs state it.

## 1. Route it to a controller that authenticates by signature

```ruby
# config/routes.rb
namespace :webhooks do
  post :acme, to: "acme#create"   # POST /webhooks/acme → Webhooks::AcmeController#create
end
```

Inherit from `ActionController::API`, or from a base that adds no user authentication. If the app's controllers inherit from `ActionController::Base`, add `skip_forgery_protection` to this controller only.

**Done when:** `bin/rails routes | grep webhooks` shows one `POST` route, and the controller's filter chain has no user-auth or CSRF check.

## 2. Verify the signature on the raw body

```ruby
# app/services/acme_signature.rb
module AcmeSignature
  TOLERANCE = 5.minutes.to_i

  def self.secret
    ENV.fetch("ACME_WEBHOOK_SECRET") # a missing secret raises: the check fails closed
  end

  def self.valid?(payload, signature, timestamp)
    return false if signature.blank? || timestamp.blank?
    return false if (Time.current.to_i - timestamp.to_i).abs > TOLERANCE # replay window

    expected = OpenSSL::HMAC.hexdigest("SHA256", secret, "#{timestamp}.#{payload}")
    ActiveSupport::SecurityUtils.secure_compare(expected, signature) # constant-time
  end
end
```

Read the body with `request.raw_post`. Rails has already parsed it into `params`, but re-serialising `params` never reproduces the provider's exact bytes, so the signature can't match, and the usual "fix" is to switch verification off. Keep the secret wherever the app keeps secrets (credentials or ENV).

**Done when:** a request with a wrong signature, a missing header, or a timestamp outside the window is rejected before any parsing or database write.

## 3. Record the event once, enqueue it, acknowledge

One table serves every provider. Its unique index makes a duplicate delivery a no-op:

```ruby
class CreateWebhookEvents < ActiveRecord::Migration[8.0]
  def change
    create_table :webhook_events do |t|
      t.string   :provider,   null: false
      t.string   :event_id,   null: false
      t.string   :event_type, null: false
      t.jsonb    :payload,    null: false
      t.datetime :processed_at
      t.timestamps
    end
    add_index :webhook_events, %i[provider event_id], unique: true
  end
end
```

```ruby
# app/controllers/webhooks/acme_controller.rb
module Webhooks
  class AcmeController < ActionController::API
    def create
      payload = request.raw_post
      unless AcmeSignature.valid?(payload, request.headers["X-Acme-Signature"], request.headers["X-Acme-Timestamp"])
        return head :unauthorized
      end

      event = JSON.parse(payload)
      record = WebhookEvent.create!(provider: "acme", event_id: event.fetch("id"),
                                    event_type: event.fetch("type"), payload: event)
      ProcessWebhookEventWorker.perform_async(record.id)
      head :ok
    rescue JSON::ParserError
      head :bad_request
    rescue ActiveRecord::RecordNotUnique
      # A retry of an event we already hold. Re-enqueue it if it never finished:
      # the job is idempotent, and this heals an enqueue that was lost.
      existing = WebhookEvent.find_by!(provider: "acme", event_id: event.fetch("id"))
      ProcessWebhookEventWorker.perform_async(existing.id) unless existing.processed_at
      head :ok
    end
  end
end
```

| Situation | Respond | Why |
|---|---|---|
| Recorded, new or duplicate, including event types you don't handle | `200` | Anything else triggers retries, and some providers disable an endpoint that keeps failing |
| Bad or missing signature, stale timestamp | `401` | The request is not from the provider |
| Signed, but the body isn't JSON | `400` | A retry won't fix it |
| You couldn't record it (database down) | `5xx`: let it raise | The provider's retry is your recovery |

**Done when:** a valid delivery writes one row and enqueues one job, and a repeat writes nothing and still returns `200`.

## 4. Process in an idempotent job

```ruby
# app/workers/process_webhook_event_worker.rb
class ProcessWebhookEventWorker
  include Sidekiq::Job
  sidekiq_options queue: :webhooks, retry: 10

  def perform(webhook_event_id)
    event = WebhookEvent.find(webhook_event_id)
    event.with_lock do                 # one worker per event, even when retries overlap
      next if event.processed_at       # `next` exits normally; an early `return` here has changed meaning across Rails versions
      AcmeEvents.handle(event.event_type, event.payload)
      event.update!(processed_at: Time.current)
    end
  end
end
```

- `AcmeEvents.handle` dispatches on the type and **logs and skips types it doesn't know**.
- **Decide state from the source of truth.** When order matters (payments, subscriptions), either fetch the object's current state from the provider's API by id, or only move a record forward: an old `payment.pending` event must never move a `paid` order backwards.
- Do slow external calls *before* `with_lock`, then lock and write. A row lock held across an HTTP call blocks every other worker on that row. For money, also follow step 5 of `rails-sidekiq-job`.

**Done when:** running the job twice for one event applies the effect once, and an unknown event type completes without raising.

## 5. Test the contract

```ruby
# spec/requests/webhooks/acme_spec.rb
require "sidekiq/testing"

RSpec.describe "POST /webhooks/acme", type: :request do
  let(:secret) { "whsec_test" }
  let(:body)   { { id: "evt_1", type: "payment.succeeded", data: { order_id: 42 } }.to_json }

  before { allow(AcmeSignature).to receive(:secret).and_return(secret) }

  def deliver(body, at: Time.current.to_i, signature: nil)
    signature ||= OpenSSL::HMAC.hexdigest("SHA256", secret, "#{at}.#{body}")
    post "/webhooks/acme", params: body, headers: {
      "CONTENT_TYPE" => "application/json",
      "X-Acme-Signature" => signature,
      "X-Acme-Timestamp" => at.to_s
    }
  end

  it "records a signed event and enqueues it" do
    expect { deliver(body) }
      .to change(WebhookEvent, :count).by(1)
      .and change(ProcessWebhookEventWorker.jobs, :size).by(1)
    expect(response).to have_http_status(:ok)
  end

  it "acknowledges a duplicate without recording it twice" do
    deliver(body)
    expect { deliver(body) }.not_to change(WebhookEvent, :count)
    expect(response).to have_http_status(:ok)
  end

  it "rejects a forged signature" do
    expect { deliver(body, signature: "forged") }.not_to change(WebhookEvent, :count)
    expect(response).to have_http_status(:unauthorized)
  end

  it "rejects a replay outside the tolerance window" do
    deliver(body, at: 10.minutes.ago.to_i)
    expect(response).to have_http_status(:unauthorized)
  end
end
```

Add a worker spec that runs `perform` twice and asserts the effect happened once (the pattern is in `rails-sidekiq-job`). Where you can, replace the hand-built body with a real payload captured from the provider's dashboard.

**Done when:** the request spec covers signed, duplicate, forged and replayed deliveries, and the worker spec proves a second run is a no-op.

## Stop and ask

Check with a human before you:

- write the verifier from memory because you can't find the provider's documented scheme, or ship with no signing secret configured for an environment. A receiver goes out with verification on, or it doesn't go out;
- trust the payload's amount or status for something that moves money or grants access, instead of re-fetching it from the provider;
- build for a provider that can't sign its requests at all. That needs a different design (an IP allowlist plus re-fetching by id), and the choice is a security decision.

## Common mistakes this skill prevents

- Verifying `params.to_json` instead of `request.raw_post` — every signature fails, and someone disables the check "temporarily".
- `==` for the comparison — it leaks timing; `secure_compare` doesn't.
- Doing the work inside the request — timeouts, then retries, then double processing.
- No unique index — two overlapping retries both insert and both process.
- `500` or `422` for event types you don't handle — a retry storm, then a disabled endpoint.
- Trusting arrival order — a late `pending` overwrites `paid`.
- Logging whole payloads or signature headers — payloads often carry personal data; log the event id and type.

## Checklist before you call it done

- [ ] Signature scheme taken from the provider's docs, or the provider's SDK verifier used.
- [ ] Verification runs on `request.raw_post` with a constant-time compare and a replay window, before any parse or write.
- [ ] A missing secret fails closed.
- [ ] Events are recorded under a unique `(provider, event_id)` index; duplicates return `200`.
- [ ] The request only verifies, records, enqueues and acknowledges; the work happens in a job.
- [ ] The job is idempotent, locks the event, ignores unknown types, and doesn't trust arrival order.
- [ ] Specs cover signed, duplicate, forged and replayed deliveries, plus a second job run.

## Report back

Tell the human the URL to register with the provider, the name of the setting that holds the signing secret, which event types are handled, and the spec results.
