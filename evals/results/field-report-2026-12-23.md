# Field report, 2026-12-23: sweep, fixes and verification on a local analysis tool

A report from a session that used the skill on a private project: a local analysis tool with one
operator, no accounts and no tenants. The session ran the edition without scripts for part of
the work. It ran a sweep, wrote fixes, had them verified in two rounds by different verifiers,
and rechecked three zones fixed the day before. The project, its zones and its findings are not
named here. The report is the session's own account, summarized; the full verification result
was still pending when it was written.

## What held, in the session's words

- The six-field gate removed a candidate the session would have reported as Medium the day
  before: the reviewer filled in the actor honestly (the operator himself), and the refusal
  followed.
- "Never the same verifier in round two": round 2 found that a round-1 problem had been moved,
  not fixed. The first verifier would not have looked there.
- The verdict per group in verify-fix: one group came back `BROKEN` and did not hide the other
  seven.
- Run or read on every claim: both verifiers kept to it.

## Where the text left a choice, and what was done

| # | Observation | Outcome |
|---|---|---|
| 1 | "No helper script" in the edition without scripts does not say whether a `git show` loop or a line appended with inline code breaks it | Adopted as text (`references/without-scripts.md`) |
| 2 | Reproduction tests were renamed when the fix landed; the commands in the index hold the file name, so every entry became `inconclusive`, and the session rewrote the commands against the "never rewritten" rule | Adopted as text: the final name from the start, and the renamed path as the one allowed rewrite |
| 3 | A verifier reported `status: open` on fixed entries as a problem; it had only the diff and the finding | Adopted as text: one line in the verifier's inputs |
| 4 | A reviewer marked a line as out of zone when its file was wholly in the zone; caught at verification | Adopted as text: Scope is a list of paths, checked before accepting "out of zone" |
| 5 | Rechecking three fixed zones produced three reports with empty tables that say nothing the log does not | Deferred, below |
| 6 | One zone's name was a token run of another's; matching by hand noticed, `sweep_status.py` would have taken the wrong report | Fixed in the script with a test; said in the hand procedure |
| 7 | The recheck log written by hand has no `where` | Adopted as text |
| 8 | After a `RISK`, the session fixed the five Low items and verified nothing after; the last change was read by no one | Adopted as text: Low items are accepted or fixed in a separate change with its own round |
| 9 | A guard test written with a fix had an assertion that passed either way; the session caught it by reading | Adopted as text: each new guard is run once without the fix |
| 10 | The severity anchors speak of tenants, authentication and money; for a local tool the session wrote its own scale in the brief | Adopted as text: a second set of anchors, by what leaves the machine |
| 11 | Cost: about 190 thousand tokens for one sweep reviewer, 175 and 115 thousand for the two verifiers; almost half of the first went on pre-reading old reports, which the reviewer said it did by search, not in full | Deferred, below |

## Deferred, and why

- **A recheck with nothing new read as a registry line plus the log, with no report (5).** The
  filenames of the reports are what `sweep_status.py` derives "last run" from, and evals 6 and 7 grade
  a recheck run. The change touches the script, the evaluation and the reference together.
- **A per-zone digest in the registry as the pre-read (11).** The largest cost in the report,
  and the change with the most risk: the brief's "anything closed in a previous report" rests
  on the reviewer having read those reports. It goes in with a measured run that shows the
  digest does not bring back closed findings.
