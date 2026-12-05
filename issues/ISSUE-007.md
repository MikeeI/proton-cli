# ISSUE-007 — drive export: renamed and changed file leaves its old copy

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/39
Contribution-Priority: Low
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: Drive's export `download` discards the previous path that `ledger.Place` returns, so a file whose name and revision both changed leaves its old copy on disk.

## Reach-and-Impact

Reach [S]: `account export` of Drive files renamed or moved and edited between two runs; `copyPhoto` has the same `now, _` shape.
Impact [S]: The export keeps a stale, untracked copy under the old path; a later file wanting that name gets ` (2)`.

## Evidence

- [S] `internal/service/drive/copy.go:205-219` — `now, _, err := ledger.Place(...)`; the old path is never removed.
- [S] `internal/service/drive/copy.go:137-156` — a rename without a new revision is moved by `held`.
- [S] `internal/service/mail/copy.go:251-254` — mail removes the old pair when `was != now`.
- [S] `internal/export/ledger.go:143-170` — `Place` returns the previous path as `was` and re-keys `taken` to the new one.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- `https://github.com/roman-16/proton-cli/issues/28` — Distinct; Takeout request, not export bookkeeping.

Contribution fit: New contribution — no thread owns export path changes.

## Proposed-Change

In `download`, keep `was` and remove it after `Stream` succeeds when it differs from `now`, as mail's `copyOne` does.

## Scope-and-Constraints

- Preserve: export retention of files deleted on Drive.
- Exclude: pruning files gone from the account.
- Cost: one branch in `download` (and `copyPhoto`).

## Verification

- Scenario: rename and edit one file, export twice → only the new path exists.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: account export: a Drive file renamed and changed between two runs leaves its old copy behind

Body:

````markdown
### What happened

I expected a Drive file that was renamed (or moved) and edited between two `proton account export` runs to end up once in the copy, under its new path.

Instead, the new revision is written to the new path and the old copy stays where it was, untracked. `download` takes the new location from `ledger.Place` and discards the previous one ([drive/copy.go#L205-L219](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/drive/copy.go#L205-L219)).

A rename on its own is handled: `held` moves the file ([drive/copy.go#L137-L156](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/drive/copy.go#L137-L156)). Mail also removes the old pair of files when a message's location changes ([mail/copy.go#L251-L254](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/mail/copy.go#L251-L254)). A rename combined with a new revision is the one path that does neither. The copy left behind holds stale content under a name the ledger no longer owns. Nothing removes it later, and a file that later wants that name gets ` (2)`. `copyPhoto` has the same `now, _, err := ledger.Place(...)` shape.

I found this by reading the source and did not run it against an account.

A fix: in `download`, keep the previous path and remove it once `Stream` succeeds, if it differs from the new one, as mail's `copyOne` does.

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875).
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
