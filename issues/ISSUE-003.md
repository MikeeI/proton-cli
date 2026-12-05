# ISSUE-003 — mail: `drafts delete` deletes any message given its full ID

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/35
Contribution-Priority: Medium
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: `ResolveDraft` scopes only subject lookups to the Drafts folder and returns a full ID unchecked, so `drafts delete` reaches any message.

## Reach-and-Impact

Reach [S]: `mail drafts delete` with a full ID, or with a short ID that `StepExpand` resolves from the cross-collection cache.
Impact [S]: A received or sent message is deleted permanently through `/mail/v4/messages/delete`; the confirmation table is headed "drafts", and `--yes` skips it.
Impact [A]: Proton accepts that endpoint for non-draft messages, as `mail messages delete` relies on; not run against an account.

## Evidence

- [S] `internal/service/mail/drafts.go:93-106` — `if ref.Full(r) { return r, nil }` precedes the `Folder: labelDrafts` lookup; the comment promises a draft command "can never reach a message that has already gone out".
- [S] `internal/cli/mail/drafts.go:206-233` — `ByRef` calls `ResolveDraft`, then `FindMessage`, then `Mail.Delete`.
- [S] `internal/service/mail/mutations.go:97-99` — `Delete` is the same batch `mail messages delete` sends for any selection.
- [S] `internal/idcache/cache.go:121-156` — `Resolve` matches short IDs across every collection.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- `https://github.com/roman-16/proton-cli/issues/13` — Distinct; Bridge backend proposal.

Contribution fit: New contribution — no thread owns draft scoping.

## Proposed-Change

For a full ID, check that the message carries the Drafts label (`FindMessage` already returns its labels) and answer `NotFound` otherwise.

## Scope-and-Constraints

- Preserve: subject resolution within Drafts; deletion of real drafts by ID.
- Exclude: `drafts update`/`send`, where Proton's own refusal is not established here.
- Cost: one label check in the full-ID branch.

## Verification

- Offline test: `mail drafts delete <full ID of an inbox message>` → `NotFound`, no delete request sent.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: mail drafts delete permanently deletes any message whose full ID it is given, not only drafts

Body:

````markdown
### What happened

I expected `proton mail drafts delete REF` to refuse anything that is not a draft. `ResolveDraft` limits a subject lookup to the Drafts folder "so editing or sending a draft by subject can never reach a message that has already gone out" ([drafts.go#L91-L106](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/mail/drafts.go#L91-L106)).

Instead, a full message ID goes straight through. `ResolveDraft` returns it unchecked when `ref.Full(r)` is true, `FindMessage` returns that message's row, and `draftsDeleteCmd` passes it to `Mail.Delete` ([cli/mail/drafts.go#L206-L233](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/mail/drafts.go#L206-L233)). That is the same `/mail/v4/messages/delete` request `mail messages delete` sends for any message ([mutations.go#L96-L99](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/mail/mutations.go#L96-L99)). A short ID behaves the same way, because `StepExpand` resolves it from the cache across every collection ([cache.go#L121-L156](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/idcache/cache.go#L121-L156)).

As a result, an ID pasted from the wrong listing permanently deletes a received or sent message. The command does ask first, but its table is headed "drafts", and a script running with `--yes` skips the question entirely.

I found this by reading the source and did not run it against an account.

A fix: when given a full ID, check that the message carries the Drafts label (`FindMessage` already returns its labels), and answer `NotFound` otherwise, the same as for a subject that matches no draft.

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875).
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
