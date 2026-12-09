# Inbound Webhooks — triggering a workflow step

AIHF lets an external HTTP `POST` **trigger a workflow step**. This is a first-class workflow construct:
you declare a webhook trigger in `workflow.yaml`, and the platform turns

```
POST /webhooks/o/{orgId}/{webhookId}
```

into a synchronous run of one of your workflow's entry steps. **Your step handler owns validation** (it
verifies the provider's signature / payload), and the handler's HTTP response status is returned straight
back to the caller — so providers like Stripe get a proper `2xx` ack or a `5xx`-to-retry.

> **Two kinds of webhook.** This guide covers the **synchronous, developer-validated** trigger
> (`spec.services.webhook`) — verify-and-act in the request, deterministic response. It is separate from
> the asynchronous, AI-mediated agent event pipeline used by AI workers. Use this one when you need a
> deterministic response and own the validation logic (payments, provider callbacks, integrations).

---

## 1. How it works

```
POST /webhooks/o/{orgId}/{webhookId}
        │
        ▼
  AIHF platform security PRE-GATE  (before any workflow code runs)
   • webhook is registered?            → 404 if not
   • Content-Type allowed?             → 415
   • body within size cap?             → 413
   • source IP in allowlist? (opt)     → 403
   • replay of an already-processed body? → 200 (idempotent no-op)
   • outer gate HMAC valid? (opt)      → 401
        │  (all pass)
        ▼
  Runs your entry step AS the trigger's least-privilege service account
  (audited, level-0 session — the same service-account → session construct as public signup)
        │
        ▼
  Your handler validates + acts, returns a Response → that status is the webhook's HTTP response
```

The platform pre-gate is defence-in-depth so a raw/oversized/replayed/unregistered payload never reaches
your code. **Cryptographic + payload validation is yours** (see §4).

---

## 2. Declare the trigger (`workflow.yaml`)

Add `spec.services.webhook` (full field reference in [WORKFLOW_YAML.md](./WORKFLOW_YAML.md)):

```yaml
spec:
  services:
    notification_rules: []
    cost_limits: { max: 0.001, alertAt: 0.0008 }
    webhook:
      triggers:
        - id: "stripe"                        # → POST /webhooks/o/{orgId}/stripe
          entry_step: "receive-stripe-event"  # a workflow-entry step
          service_account: "sa_payments"      # workflow-bound, least-privilege identity
          content_types: ["application/json"]
          # ip_allowlist: ["3.18.12.63/32", ...]   # optional (e.g. the provider's published ranges)
          # require_gate_secret: true               # optional outer HMAC pre-gate
```

---

## 3. The entry step — keep it condition-less

The `entry_step` must be a `workflow-entry` step. **Give it no `conditions`.** A condition-less step hits
the platform's "no transition" path, which returns **your handler's Response verbatim** (status + body).
That is what gives you the webhook response contract:

| Handler returns | Webhook responds | Caller (e.g. Stripe) |
|-----------------|------------------|----------------------|
| `200` | `200` | success — stops retrying |
| `4xx` | `4xx` | permanent reject — does not retry |
| `5xx` (or throw) | `5xx` | transient — retries later |

If the step instead transitions (matches a condition), the caller receives the platform's transition
JSON, not your status — so do **not** add conditions to a webhook entry step.

`workflow.yaml`:

```yaml
  steps:
    - id: "receive-stripe-event"
      name: "Receive Stripe Event"
      type: 'workflow-entry'
      permissions:
        required_groups: ["payments-service"]
        allow_virtual_group: false
        required_level: 0           # the webhook runs at level 0
      # no conditions — event sink; the handler's Response passes through
```

`bundle.yaml` (the handler is reached at the apiRoute `/api`):

```yaml
steps:
  - id: "receive-stripe-event"
    route: '/receive-stripe-event'
    domain: 'app'
    ui:
      css: ''
      script: ''
      dynamic: 'ui/empty-body.ts'    # no human UI; stub to satisfy the manifest
    api:
      - route_match: '/api'
        file: 'api/receive-stripe-event.ts'
        input:
          - name: '_webhook'
            type: 'string'
        output: []
```

---

## 4. The handler — what it receives, and validating

The platform passes the inbound request to your handler as `sanitisedInput`, with everything under a
`_webhook` object:

```jsonc
{
  "_webhook": {
    "bodyB64": "...",        // the EXACT raw request body, base64-encoded (byte-faithful)
    "headers": { "stripe-signature": "...", "content-type": "application/json", ... },
    "query":   { },          // any URL query params
    "sourceIp": "3.18.12.63",
    "orgId":   "acme",
    "webhookId": "stripe"
  }
}
```

`bodyB64` is the raw body **before any parsing**, so a signature computed over the exact bytes verifies.
Decode it, read the signature header, and validate:

```typescript
import { AIHFPlatform } from '@aihf/platform-sdk';

export async function invokedByAIHF(
  sdk: AIHFPlatform,
  workflowName: string,
  workflowVersion: number,
  workflowStepId: string,
  taskId: string,
  sanitisedInput: string
): Promise<Response | null> {
  const { _webhook } = JSON.parse(sanitisedInput || '{}');
  const headers = _webhook?.headers || {};
  const rawBody = _webhook?.bodyB64 ? decodeB64(_webhook.bodyB64) : '';
  const signature = headers['stripe-signature'] || '';

  if (!rawBody || !signature) {
    return json({ error: 'Missing body or signature' }, 400);
  }

  // DEVELOPER-OWNED VALIDATION — throws on bad/old/missing signature.
  let event;
  try {
    event = await sdk.billing.verifyStripeSignature(rawBody, signature);
  } catch {
    return json({ error: 'Invalid signature' }, 400);   // 4xx → no retry
  }

  // ...act on event.type (idempotently — dedup on event.id)...

  return json({ received: true, id: event.id }, 200);    // 2xx → ack
  // throw / return 500 for a transient failure → the caller retries
}

function decodeB64(b64: string): string {
  const bin = atob(b64);
  const bytes = new Uint8Array(bin.length);
  for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
  return new TextDecoder().decode(bytes);
}
function json(data: unknown, status: number): Response {
  return new Response(JSON.stringify(data), { status, headers: { 'Content-Type': 'application/json' } });
}
```

### Validation primitives

| Need | Call |
|------|------|
| Verify a **Stripe** webhook | `await sdk.billing.verifyStripeSignature(rawBody, sig)` → verified `StripeEvent` (throws on failure) |
| Verify a generic **HMAC-SHA256** signature (e.g. Slack) | `await sdk.webhooks.verifyHmac(rawBody, sig, 'slack')` → `boolean` |

`verifyHmac` checks the hex HMAC of `rawBody` against a per-tenant secret an admin stores under the given
name. Always compute signatures over the decoded `bodyB64`, never over a re-serialized object.

### Idempotency

The platform records a replay fingerprint only on a **successful (2xx)** response, so a failed event is
retryable. Still do your own **semantic** idempotency (e.g. skip if you've already recorded the Stripe
`event.id`) — providers can deliver the same event more than once.

---

## 5. Setup checklist (per tenant)

1. **Service account** — create the `service_account` entity (e.g. `sa_payments`): `active`, a member of
   the step's `required_groups`, and holding the `magic.link` permission (the trigger runs as this
   identity via a short-lived level-0 session).
2. **Deploy** the workflow (it registers the webhook route automatically).
3. **Secrets** — store the provider secret the handler verifies against (e.g. Stripe's `whsec_…`). For the
   optional outer gate HMAC, set it from the admin **Webhooks** tab.
4. **Point the provider** at `https://<app-domain>/webhooks/o/{orgId}/{webhookId}`.
5. **Verify** in the admin **Webhooks** tab — it lists each registered trigger, its target
   workflow/step/service-account, and whether an outer gate secret is set.

---

## 6. A non-Stripe example (Slack)

```yaml
# workflow.yaml
    webhook:
      triggers:
        - id: "slack"
          entry_step: "slack-command"
          service_account: "sa_slack_bot"
          content_types: ["application/json", "application/x-www-form-urlencoded"]
```

```typescript
// api/slack-command.ts
const { _webhook } = JSON.parse(sanitisedInput || '{}');
const rawBody = decodeB64(_webhook.bodyB64);
const sig = _webhook.headers['x-slack-signature'] || '';
if (!(await sdk.webhooks.verifyHmac(rawBody, sig, 'slack'))) {
  return new Response('bad signature', { status: 401 });
}
// ...handle the slash command, return 200...
```

---

## 7. Security notes

- The route is **public and session-less** — the pre-gate + your handler's validation are the only trust
  boundary. Always verify a signature; never trust the payload alone.
- Keep the `service_account` **least-privilege** and bound to this one workflow, so a compromised handler
  can't act beyond it.
- `ip_allowlist` is defence-in-depth; providers rotate IP ranges, so treat it as configurable, not a
  substitute for signature verification.
- Secrets are stored per tenant and are never returned by the admin API (it reports only whether one is set).

## Related

- [Workflow.yaml Reference](./WORKFLOW_YAML.md) — the `spec.services.webhook` schema
- [Payments](./PAYMENTS.md) — Stripe billing + webhook-driven subscription state
- [SDK Reference](./SDK_REFERENCE.md) — `sdk.webhooks`, `sdk.billing`
