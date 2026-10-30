# Accounts, Plans and Usage

> **Honest status:** the hosted langsuite service is **not deployed** ([#20](https://github.com/ao3575911/langsuite/issues/20)). Handles live in a local registry, nobody is billed, and `login` cannot succeed. Everything else works locally on the free plan.

| Feature | Status |
|---|---|
| Handles `$langsuite/<user>/<workspace>` (local registry) | Built |
| Badges, streaks, gamification toggle | Built |
| `usage` quota and invoice preview from local ledger | Built (nothing is charged) |
| `login` device code (RFC 8628), `logout` | Client side built; no server to sign in to |
| Stripe webhook handling | Test mode only; live mode refused |
| Hosted accounts, `workspace sync`, tenants | **Not deployed** |

## Handles

```text
$ langsuite account suggest --name "Ada Lovelace" --languages ocaml,lisp
ada_lovelace
ada_ocaml
ada_lisp

$ langsuite account claim ada_l
Handle is now ada_l. You are in $langsuite/ada_l/lisp-survey.

$ langsuite account
$langsuite/ada_l/lisp-survey
handle: ada_l
private: no
linked chats: none
```

Rules: 3–20 chars of `a-z 0-9 _`; look-alike and profanity checks; renames every 30 days, with the old handle held for 180 days. `account private`, `account link` (gives a code for Telegram `/link`), `account lookup`.

## Usage and plans

```text
$ langsuite usage
Plan: free · 2026-10 · 0/100 metered runs (0.0%)
Invoice preview: 0.00 AUD (nothing is charged)

$ langsuite login
error: The hosted langsuite service is not live yet, so there is nothing to sign in to.
hint: Everything else works locally on the free plan. Set LANGSUITE_API_URL to a langsuite server to
use device login.
```

`login` exits 4; reaching 100% of the quota exits 5.

## Gamification

```text
$ langsuite badges
★ First finding     1/1  save 1 finding
· Collector        1/10  save 10 findings
· Archivist        1/50  save 50 findings
· Note taker        1/5  add 5 notes
· Curious          0/25  run 25 commands
· Week streak       1/7  7 active days in a row
· Month streak     1/30  30 active days in a row
$ langsuite streak
Current streak: 1 day(s). Best: 1. Active days: 1.
```

Turn off with `langsuite settings gamification off`.
