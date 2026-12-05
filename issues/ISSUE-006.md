# ISSUE-006 — proton: `Pages` stops at `pageLimit` without telling its caller

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/38
Contribution-Priority: Low
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: `proton.Pages` returns `nil` after `pageLimit` pages, so `All`, `Window` and their callers cannot tell a cut walk from a complete one.

## Reach-and-Impact

Reach [S]: Every walk through `Pages`/`All`/`Window`; the cut needs 1000 full pages (150,000 messages for a mail `--limit 0` listing or bulk verb).
Impact [O]: A fetch that always reports more yields 1000 rows and `err=<nil>`.
Impact [S]: Mail with `--limit 0` reports the shown count as the total, so the cut list is presented as complete.

## Evidence

- [S] `internal/proton/pages.go:18-24` — comment: "the caller records the short answer".
- [S] `internal/proton/pages.go:31-45` — the loop ends with `return nil` after `pageLimit`.
- [S] `internal/cli/mail/select.go:196-207` — `total` returns `shown` when `Size == 0`.
- [O] Throwaway `TestReproPageLimit` (`internal/proton`), go1.27.4 linux/amd64 → `fetches=1000 rows=1000 err=<nil>`.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- `https://github.com/roman-16/proton-cli/issues/31` — Related pattern (silent short listing), different owner, fixed.

Contribution fit: New contribution — the transport-level cap has no thread.

## Proposed-Change

Return a dedicated error (or `skip.Record`) when `pageLimit` is reached, so callers fail or warn.

## Scope-and-Constraints

- Preserve: the 1000-page guard against endpoints that never stop.
- Exclude: changing page sizes.
- Cost: callers that treat the error as fatal may need a skip instead.

## Verification

- Unit test: `All` with an always-more fetch → non-nil error.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: proton.Pages stops after 1000 pages without telling its caller, and mail --limit 0 then presents the cut list as complete

Body:

````markdown
### What happened

I expected a walk that reaches `pageLimit` to end in an error or a counted skip, as the comment on it says: "Stopping is the honest end of a request nobody can wait out, and the caller records the short answer" ([pages.go#L18-L24](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/proton/pages.go#L18-L24)).

Instead, `Pages` returns `nil` after the 1000th page ([pages.go#L31-L45](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/proton/pages.go#L31-L45)). Neither `All` nor `Window` passes on that the walk stopped early, so no caller has anything to record. Mail also discards the server's count when the whole result was asked for: with `--limit 0`, `total` returns the number of rows shown ([select.go#L196-L207](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/mail/select.go#L196-L207)), so the footer and the JSON present the cut list as everything.

A throwaway test with a fetch that always reports more:

```text
fetches=1000 rows=1000 err=<nil>
```

This takes 1000 full pages to reach: 150,000 messages for a mail listing or bulk verb with `--limit 0`, and fewer for endpoints with smaller pages. That is rare, but when it happens the answer is silently short.

A fix: return a dedicated error (or a `skip.Record`) when `pageLimit` is reached, so callers either fail or warn.

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source and confirmed it with a throwaway unit-level test, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875), built with go1.27.4 on linux/amd64.
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
