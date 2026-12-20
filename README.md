# Ziad Assy

Backend-leaning developer working in Python and TypeScript. I build small,
tested pieces of infrastructure around webhooks and payments, and I keep the
tests honest: every project below has a suite you can run yourself.

## Projects

| Repo | Stack | What it does | Tests |
| --- | --- | --- | --- |
| [webhook-idempotency](https://github.com/ziadassy/webhook-idempotency) | Python 3, stdlib + pytest | Exactly-once webhook delivery: atomic claims (in-memory and SQLite), retry with backoff, re-claim of failed events on redelivery, deep metadata merge for partial payloads | 27 |
| [webhook-signature-verifier](https://github.com/ziadassy/webhook-signature-verifier) | TypeScript, Node 22, no runtime deps | Stripe-style `t=,v1=` signature parsing, HMAC-SHA256 verification in constant time, replay window, secret rotation with two active secrets, framework-agnostic handler | 17 |

## How I work

- Reproduce first: a failing test that shows the bug before any fix.
- Fix at the layer that owns the problem, not at the call site.
- Prove it: tests that fail before the change and pass after, and a README that
  says what the code does and why.
