# ISSUE-002 — localfile: `SafeName` byte cut drops extensions and breaks export idempotency

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/34
Contribution-Priority: High
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: `localfile.SafeName` shortens with `out[:maxLen]` at byte 120, which drops the extension and can split a multi-byte character into invalid UTF-8.

## Reach-and-Impact

Reach [S]: Every local name built by `SafeName`: `drive items download`, `kit.Destination`, `mail messages export`, and the `account export` copies of Drive, Mail and Calendar.
Impact [O]: In a unit-level simulation of `held`/`download` against the real `Ledger`, a file whose cut lands mid-character is downloaded again and written as ` (2)`, ` (3)` … on every run.
Impact [S]: `encoding/json` coerces the invalid path to U+FFFD in the ledger, so Mail exports re-render and rewrite each affected message on every run.
Impact [O]: Names over 120 bytes lose their extension (`hasPdf=false`).
Impact [A]: On macOS, APFS likely refuses the invalid name outright; not reproduced.

## Evidence

- [S] `internal/localfile/file.go:170` — `out = strings.TrimSpace(out[:maxLen])`.
- [S] `internal/export/ledger.go:99-109`, `:172-193` — entries are written with `json.Marshal`, which replaces invalid bytes with U+FFFD.
- [S] `internal/service/drive/copy.go:137-140` — `held` requires `Exists(c.Path(e.Path))`; `ledger.go:143-170` `Place` then finds the on-disk name taken and picks ` (n)`.
- [S] `internal/service/mail/copy.go:197-212` — `due` re-owes the message when `present(e.Path)` is false.
- [O] Throwaway `TestReproSafeNameLedger` in `internal/export` mirroring `held`/`download` for `"a"+14×"報告書"+".pdf"`, three runs, go1.27.4 linux/amd64 → `SafeName valid UTF-8=false len=120 hasPdf=false`; runs 1–3 wrote `…\xe5\xa0`, `…\xe5\xa0 (2)`, `…\xe5\xa0 (3)`; `files in drive/: 3`.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- No candidate mentions file-name truncation, export duplicates, or `SafeName`.

Contribution fit: New contribution — no thread owns local name shortening.

## Proposed-Change

Cut at a rune boundary and keep the extension from `splitExt`, shortening only the stem.

## Scope-and-Constraints

- Preserve: the 120-byte bound, Windows-safe character replacement, trailing-dot trimming.
- Exclude: migrating existing export ledgers that already hold coerced paths.
- Cost: one function; existing copies with cut names get one more rewrite under the new name.

## Verification

- Unit test: `SafeName` of a 130-byte CJK name with `.pdf` → valid UTF-8, ends in `.pdf`, ≤120 bytes.
- The throwaway three-run ledger scenario → one file after three runs.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: SafeName cuts names at 120 bytes: they lose their extension, can become invalid UTF-8, and a drive export then adds a new copy on every run

Body:

````markdown
### What happened

I expected a long file name to be shortened to something that still opens with the right program and that `proton account export` recognises on the next run.

Instead, `localfile.SafeName` cuts the name at byte 120 ([file.go#L157-L178](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/localfile/file.go#L157-L178)). This has two effects:

- The extension is cut off with the rest, so `drive items download` and `account export` write `…報告書` instead of `….pdf`.
- The cut can land inside a multi-byte character, which leaves a name that is not valid UTF-8.

The second effect breaks the export ledger. `encoding/json` replaces invalid bytes with U+FFFD, so the path the ledger stores is not the path on disk. On the next run, `held` cannot find the file ([drive/copy.go#L137-L156](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/drive/copy.go#L137-L156)), so it is downloaded again. `Place` ([ledger.go#L143-L170](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/export/ledger.go#L143-L170)) then finds the original name taken on disk and picks ` (2)`, then ` (3)` on the next run, and so on. Mail exports re-render and rewrite every such message on every run for the same reason ([mail/copy.go#L197-L212](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/service/mail/copy.go#L197-L212)).

I reproduced this with a throwaway test in `internal/export` that does what `held` and `download` do for one Drive file named `"a" + strings.Repeat("報告書", 14) + ".pdf"`, run three times against the same directory:

```text
SafeName valid UTF-8=false len=120 hasPdf=false
run 1: downloaded again to "drive/a報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書\xe5\xa0"
run 2: downloaded again to "drive/a報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書\xe5\xa0 (2)"
run 3: downloaded again to "drive/a報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書報告書\xe5\xa0 (3)"
files in drive/: 3
```

The cut lands inside a character whenever a name longer than 120 bytes has multi-byte characters at that position. That includes Chinese or Japanese names of around 40 characters or more, and emoji in a long mail subject (mail export names are the timestamp, a space, and the subject). I did not try this on macOS, where I would expect APFS to refuse the invalid name outright.

A fix would cut at a rune boundary and keep the extension (`splitExt` already exists), shortening only the part before it.

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source and confirmed it with a throwaway unit-level test, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875), built with go1.27.4 on linux/amd64.
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
