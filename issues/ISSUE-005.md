# ISSUE-005 — pass: padded base32 TOTP secret rejected and dropped on import

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/37
Contribution-Priority: Medium
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: `otp.decodeSecret` decodes with `base32.NoPadding` and does not strip `=`, so an RFC 4648 padded secret fails to parse.

## Reach-and-Impact

Reach [S]: `pass items create/update --secret-file totp-uri=…`, `pass import` (via `passfile.totpURI`), and `pass items totp`.
Impact [O]: A padded secret, bare or inside an `otpauth://` URI, fails with "the TOTP secret is not valid base32".
Impact [O]: `totpURI` returns `""` for it, so an imported item silently loses its TOTP.
Impact [S]: Proton Pass on the web accepts the same secret.

## Evidence

- [S] `internal/otp/otp.go:109-129` — strips spaces, dashes and underscores, then `WithPadding(base32.NoPadding)`.
- [S] `internal/passfile/item.go:225-238` — "A secret that is not a secret at all is dropped" when `otp.Parse` fails.
- [S] `internal/cli/pass/items.go:356-361` and `:1499` — create/update refuse it; `pass items totp` fails on it.
- [S] `https://github.com/ProtonMail/WebClients/blob/2c6b60879b9819e4cf20f9e2faab52d12ed1e5d0/packages/pass/lib/otp/patch.ts#L7` — the web decoder trims trailing `=`; `otp.ts#L39` and `#L65` decode through it.
- [O] Throwaway `TestReproPadded` (`internal/otp`) and `TestReproImportDropsPadded` (`internal/passfile`), go1.27.4 linux/amd64 → `secret=GAYTEMZUGU3DOOBZMFRGGZDFMY======`; `bare padded: err=the TOTP secret is not valid base32`; `uri padded: err=the TOTP secret is not valid base32`; `totpURI(padded)=""`.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- `https://github.com/roman-16/proton-cli/issues/14` — Distinct; Pass secret-handling proposal, not base32 parsing.
- `https://github.com/roman-16/proton-cli/issues/30` — Distinct; stdin handling for create/update.

Contribution fit: New contribution — no thread owns TOTP secret decoding.

## Proposed-Change

Strip trailing `=` (`strings.TrimRight(cleaned, "=")`) before decoding in `decodeSecret`, covering all three paths.

## Scope-and-Constraints

- Preserve: rejection of secrets that are not base32.
- Exclude: other OTP parameters (digits, period, algorithm).
- Cost: one line.

## Verification

- Unit test: `otp.Parse("GAYTEMZUGU3DOOBZMFRGGZDFMY======")` → same key as without padding; `totpURI` of it → non-empty URI.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: pass: a TOTP secret with base32 padding is rejected, and pass import drops it without a word

Body:

````markdown
### What happened

I expected a TOTP secret written with RFC 4648 padding to produce a code, as it does in Proton Pass on the web. My test secret was `GAYTEMZUGU3DOOBZMFRGGZDFMY======`, a 16-byte key.

Instead, `otp.Parse` answers "the TOTP secret is not valid base32". `decodeSecret` removes spaces, dashes and underscores but not `=`, and then decodes with `WithPadding(base32.NoPadding)` ([otp.go#L109-L129](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/otp/otp.go#L109-L129)).

This affects three commands:

- `pass items create` / `update --secret-file totp-uri=…` refuse the secret ([items.go#L356-L361](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/pass/items.go#L356-L361)).
- `pass import` loses it silently: `totpURI` returns `""` when `otp.Parse` fails ([passfile/item.go#L225-L238](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/passfile/item.go#L225-L238)), so the item is imported without its TOTP and nothing reports the loss.
- `pass items totp` fails on an item that already holds such a secret ([items.go#L1499](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/pass/items.go#L1499-L1502)).

Throwaway tests in `internal/otp` and `internal/passfile`:

```text
secret=GAYTEMZUGU3DOOBZMFRGGZDFMY======
bare padded: err=the TOTP secret is not valid base32
uri padded: err=the TOTP secret is not valid base32
totpURI(padded)=""
```

The web client removes the padding before decoding (`base32ToBuf` in [packages/pass/lib/otp/patch.ts#L7](https://github.com/ProtonMail/WebClients/blob/2c6b60879b9819e4cf20f9e2faab52d12ed1e5d0/packages/pass/lib/otp/patch.ts#L7), which `parseOTPValue` in `otp.ts` decodes through).

A one-line fix in `decodeSecret` covers all three commands: `strings.TrimRight(cleaned, "=")` before decoding.

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source and confirmed it with throwaway unit-level tests, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875), built with go1.27.4 on linux/amd64.
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
