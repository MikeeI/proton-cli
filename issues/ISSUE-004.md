# ISSUE-004 — kit: capped bulk selection is cut without a "more may exist" signal

State: Submitted
Authorized-Work: Research-and-Reporting
Publication-Target: New-issue
External-Reference: https://github.com/roman-16/proton-cli/issues/36
Contribution-Priority: Medium
Root-Cause-Confidence: High
Finding-Category: Correctness
Created: 2026-12-05
Updated: 2026-12-05
Source: `upstream/main@32658758c36317e1b9f9e6b3233eef3531c23e51`

## Root-Cause

Root-Cause [S]: `kit.Select` cuts a selection to `Limit` without recording that it did, so the only "more may exist" signal is the preview footer, which non-asking or `--yes` runs never render.

## Reach-and-Impact

Reach [S]: Every bulk verb built on `kit.Select` with a cap (Mail default 150, Drive default 150, Pass) when no preview is shown: `Ordinary` actions (move, label, unlabel, star, unstar, mark read/unread) always, and asking actions under `--yes`.
Impact [S]: A filter matching 400 messages moves 150, prints `Moved 150 messages to archive.` and exits 0; the JSON result carries no `limited`.
Impact [S]: References typed on the command line beyond the cap are dropped by the same cut.

## Evidence

- [S] `internal/cli/kit/select.go:42-49`, `internal/cli/mail/select.go:83-86` — the cap promises a selection that fills it "says more may exist".
- [S] `internal/cli/kit/select.go:157-162` — explicit references and filter matches are cut alike, with nothing recorded.
- [S] `internal/ui/footer.go:59-60` — the "More may exist" sentence lives only in the table footer.
- [S] `internal/ui/result.go:103-105`, `internal/cli/kit/invoke.go:473-481` — `Ordinary` actions never ask, so no preview is drawn; `--yes` returns before asking.
- [S] `internal/ui/result.go:264-286` — the result object has no `limited`; `internal/ui/table.go:143` sets `limited` for listings only.

## Prior-Art

Coverage: issues(open+closed, all 32), PRs (disabled upstream), discussions, releases v5.6.0–v5.7.0; checked=2026-12-05.
Gaps: None.

- `https://github.com/roman-16/proton-cli/issues/10` — Distinct; generic scripting-safety proposal, no cap signal on mutation results.
- `https://github.com/roman-16/proton-cli/issues/31` — Related pattern (silent short listing), different owner (`pass` vault loop), fixed.

Contribution fit: New contribution — no thread owns mutation-result truncation.

## Proposed-Change

Record on `Selection` that the cap cut it; `Attempt`/`Mutate`/`Relocate` warn with the footer's sentence and set `limited: true` in the result object.

## Scope-and-Constraints

- Preserve: the cap itself and its defaults.
- Exclude: changing which rows are selected.
- Cost: one field on `Selection`, one on `ResultSpec`, golden updates.

## Verification

- Offline test: a 151-match filtered `mail messages move` → stderr warning and `"limited": true` in JSON.

## Publication-Blockers

None.

## Next-Action

Summary: Watch maintainer response
Action: Read the upstream thread and answer only with new evidence or requested facts.
Done-When: The maintainer fixes, declines or closes the issue, and the record is archived with that evidence.

## Publication-Draft

Target: `roman-16/proton-cli` new issue, bug template (`bug.yml`), label `bug`.
Title: Bulk verbs that do not ask stop at the --limit cap without saying more may exist

Body:

````markdown
### What happened

I expected `proton mail messages move --from newsletter@example.com --into archive`, with 400 messages matching, either to move all 400 or to say that it stopped at the cap. `defaultLimit` promises that "a mistyped filter takes a hundred and fifty messages rather than a mailbox, and says more may exist" ([mail/select.go#L83-L86](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/mail/select.go#L83-L86)), and `Selector.Limit` promises the same ([kit/select.go#L42-L49](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/kit/select.go#L42-L49)).

Instead, it moves 150, prints `Moved 150 messages to archive.` and exits 0. The JSON result has `count` and `ids` but nothing to say the list was cut ([result.go#L264-L286](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/ui/result.go#L264-L286)).

The "More may exist; raise --limit" sentence appears only in the table footer ([footer.go#L59-L60](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/ui/footer.go#L59-L60)), and that table is drawn only for `--dry-run` or a confirmation. Move, label, unlabel, star, unstar and mark read/unread never ask ([result.go#L103-L105](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/ui/result.go#L103-L105), [invoke.go#L473-L481](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/kit/invoke.go#L473-L481)), and under `--yes` nothing asks at all. References typed on the command line are cut by the same line ([kit/select.go#L157-L162](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/cli/kit/select.go#L157-L162)): naming 200 IDs under the default cap acts on the first 150 and reports success. Drive and Pass bulk verbs go through the same `kit.Select`.

I found this by reading the source and did not run it against an account.

A fix: record on the `Selection` that the cap cut it, and have `Attempt`, `Mutate` and `Relocate` print the footer's warning and set `limited: true` in the result, the way a listing already does ([table.go#L142-L143](https://github.com/roman-16/proton-cli/blob/32658758c36317e1b9f9e6b3233eef3531c23e51/internal/ui/table.go#L142-L143)).

### Output of `proton report`

```text
I have no failing run to paste. I found this by reading the source, not on an account.
Source: v5.7.0 (the files involved are identical on main at 3265875).
```

### Before filing

- [X] I am on the latest release (`proton update`), or the report above says which version this is
- [X] I have read the report I am pasting
````
