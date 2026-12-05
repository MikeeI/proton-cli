# ISSUE-001 — mail: `--older-than`/`--newer-than` rounded to whole days

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/33
Contribution-Priority: High
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: Mail converts a duration filter into an instant (`opts.Before`/`opts.After = now-d`), then `listQuery` and `bounds` read that instant as a whole day (`startOfDay`, end of day), so the duration loses its sub-day precision.

## Reach-and-Impact

Reach [S]: Every mail listing and bulk verb taking `--older-than`/`--newer-than` (messages and conversations, server and index paths), including `delete`, `trash`, `move`, `conversations update --expires`, `export`.
Impact [O]: `--older-than 1h` sends `End` = end of today, so mail received minutes ago matches; `--newer-than 1h` sends `Begin` = local midnight.
Impact [S]: Day-sized durations shift the cut by up to 24 hours; `delete --older-than … --yes` makes the extra deletion irreversible.

## Evidence

- [S] `internal/cli/mail/select.go:148` and `:155` — `opts.Before`/`opts.After = time.Now().Add(-d)`.
- [S] `internal/service/mail/messages.go:138` and `:141` — `Begin = startOfDay(After)`, `End = startOfDay(Before)+1 day-1s`.
- [S] `internal/service/mail/search.go:193` — `bounds` applies the same rounding on the index path.
- [S] `internal/cli/kit/select.go:209` — help says `e.g. 30d, 2w, 1h`; `kit.Range` doc says the flag means the same everywhere.
- [S] `internal/cli/drive/select.go:233`, `internal/cli/pass/items.go:1195` — Drive and Pass compare exact instants.
- [S] `internal/service/mail/mail_test.go:154-158` — the whole-day rounding is pinned for `--after`/`--before`.
- [O] Throwaway `TestReproOlderThanHour` in `internal/service/mail` on a scratch worktree of the Source revision, go1.27.4 linux/amd64 → `now=2026-12-05T19:37:51+01:00 older-than-1h cut=2026-12-05T18:37:51+01:00 End sent=2026-12-05T23:59:59+01:00`; `index bound=2026-12-05T23:59:59+01:00`; `newer-than-1h … Begin sent=2026-12-05T00:00:00+01:00`.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- `https://github.com/roman-16/proton-cli/issues/16` — Distinct; calendar time and automation proposal, not mail age filters.

Contribution fit: New contribution — no thread owns mail duration filters.

## Proposed-Change

Carry the two durations as exact instants in their own `ListOptions` fields, sent unrounded by `listQuery` and compared unrounded by `bounds`; `After`/`Before` keep their whole-day meaning.

## Scope-and-Constraints

- Preserve: whole-day semantics of `--after`/`--before` pinned by `mail_test.go`.
- Exclude: Drive and Pass age filters, which are already exact.
- Cost: one field pair in `ListOptions` and two query branches.

## Verification

- Unit test on `listQuery` with an older-than instant of `now-1h` → `End` equals that instant, not the end of the day.
- `go test ./internal/service/mail/` → existing day-bound test still passes.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: mail: --older-than and --newer-than are rounded to whole days, so --older-than 1h also matches mail from the last hour

Body:

````markdown
### What happened

I expected `proton mail messages trash --older-than 1h` (and every other mail listing or verb that takes the flag) to match only mail received more than an hour ago.

Instead, the bound sent to Proton is the end of today, so everything received today matches, including mail that arrived a minute ago. `--newer-than 1h` starts at local midnight instead of an hour ago. With durations measured in days, the cut moves by up to 24 hours.

The flag's help says "Match messages older than DURATION (e.g. 30d, 2w, 1h)", and `kit.Range` says `--older-than` means the same thing wherever it appears. Drive ([select.go#L233](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/drive/select.go#L227-L241)) and Pass ([items.go#L1195](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/pass/items.go#L1189-L1203)) compare against the exact instant. Mail first turns the duration into an instant ([select.go#L143-L156](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/mail/select.go#L143-L156)), and then `listQuery` treats that instant as a whole day: `Begin = startOfDay(After)`, `End = startOfDay(Before) + 1 day - 1s` ([messages.go#L137-L142](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/mail/messages.go#L137-L142)). The local index rounds the same way in `bounds` ([search.go#L193-L201](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/mail/search.go#L193-L201)).

A throwaway test in `internal/service/mail`:

```go
cut := time.Now().Add(-time.Hour)
q := listQuery(ListOptions{Before: cut}, false)  // what --older-than 1h sends
_, before := bounds(ListOptions{Before: cut})     // the index path
q2 := listQuery(ListOptions{After: cut}, false)   // what --newer-than 1h sends
```

```text
now=2026-12-05T19:37:51+01:00 older-than-1h cut=2026-12-05T18:37:51+01:00 End sent=2026-12-05T23:59:59+01:00
index bound=2026-12-05T23:59:59+01:00
newer-than-1h cut=2026-12-05T18:37:51+01:00 Begin sent=2026-12-05T00:00:00+01:00
```

This matters most for unattended runs: `mail messages delete --older-than 1h --yes` permanently deletes mail that is only minutes old, and a scheduled `trash`, `move` or `conversations update --expires` with `--older-than 30d` acts on mail up to a day younger than asked.

Rounding to whole days is correct for `--after`/`--before`, which name days, and `mail_test.go` pins that behavior. A fix that keeps it would store the two durations as exact instants in their own `ListOptions` fields. `listQuery` would send them unrounded and `bounds` would compare them unrounded, while `After`/`Before` keep their whole-day meaning.

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source and confirmed it with a throwaway unit-level test, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875), built with go1.27.4 on linux/amd64.
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
