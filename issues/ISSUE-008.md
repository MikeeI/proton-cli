# ISSUE-008 — idcache: a re-shown reference keeps its first-seen position

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/40
Contribution-Priority: Low
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: `Cache.Save` updates a re-shown entry in place (`out[i] = e`), so position means first sighting, while pruning and `Candidates` treat it as recency.

## Reach-and-Impact

Reach [S]: Profiles whose cache has reached `MaxEntries` (10,000), e.g. after `--limit 0` listings or Drive walks.
Impact [O]: A short ID shown again a moment ago is pruned and resolves to `idcache: prefix not found`.
Impact [S]: Completion offers long-known references after newer ones.

## Evidence

- [S] `internal/idcache/cache.go:89-119` — doc: "keeps the newest reading of each thing, FIFO-prunes"; `out[i] = e` at `:108`; prune `out[len(out)-MaxEntries:]` at `:115`.
- [S] `internal/idcache/cache.go:180-223` — `Candidates` documents "newest first" and iterates by position.
- [O] Throwaway `TestReproReseenPruned` (`internal/idcache`): save A, 9,999 others, then A again plus one new; resolve A's short form → `"" err=idcache: prefix not found`; go1.27.4 linux/amd64.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- No candidate mentions the short-ID cache.

Contribution fit: New contribution — no thread owns cache recency.

## Proposed-Change

On a repeat, remove the entry from its old position and append it, so position means last seen.

## Scope-and-Constraints

- Preserve: `MaxEntries`, best-effort writes, key identity.
- Exclude: cross-process merge of concurrent writers.
- Cost: one loop change.

## Verification

- Unit test: re-save an old entry, overflow the cache → the entry still resolves.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: idcache: a reference shown again keeps its first-seen place, so it is pruned first and offered last

Body:

````markdown
### What happened

I expected a short ID that a listing has just printed to resolve in the next command. `Save` "keeps the newest reading of each thing, FIFO-prunes to MaxEntries", and `Candidates` returns "newest first" ([cache.go#L89-L119](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/idcache/cache.go#L89-L119), [cache.go#L180-L223](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/idcache/cache.go#L180-L223)).

Instead, an entry that is seen again is updated where it was first stored (`out[i] = e`), so its position records the first sighting rather than the latest. Once the cache holds `MaxEntries`, the prune (`out[len(out)-MaxEntries:]`) therefore drops the long-known references a user keeps seeing, even one the screen showed a moment ago. Completion also offers them after newer ones.

A throwaway test: save A, then 9,999 other entries, then A again together with one new entry, then resolve A's short form:

```text
resolve just-shown short ID: "" err=idcache: prefix not found
```

From then on, the short ID is passed on as plain text, and the command usually answers that nothing matches. This only happens once a profile's cache has reached 10,000 entries, which takes a few `--limit 0` listings or Drive walks.

A fix: when an entry is seen again, remove it from its old position and append it, so that position means "last seen".

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source and confirmed it with a throwaway unit-level test, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875), built with go1.27.4 on linux/amd64.
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
