# Field notes, 2026-12-23: one day of use on a local analysis tool, 19 observations

Notes from a session that used the skill for a day on a private project: a local analysis tool
with one user and no server, whose product is figures and files. The session used the edition
without scripts, every check done by hand. The project, its zones and its findings are not named
here; the notes are the session's own, summarized, with what was done about each.

## What was run

| Run | Result |
|---|---|
| Recheck of 18 earlier findings | 16 fixed, 2 open by the owner's decision |
| Sweep of one zone | 5 confirmed of 11 candidates |
| Verify-fix on the fixes, two rounds, different verifiers | round 1 `BROKEN` on one group of eight, round 2 `RISK` |
| Second sweep of the same zone, on the fixed code | 4 confirmed of 9 candidates |

Two of the four findings of the second sweep were in a change nobody had verified: the Low
items of round 2, fixed after the last verdict. One was a sibling of a finding the two rounds had
called fixed, on another branch of the same function.

Cost, per fresh-context reader: about 191 thousand tokens for the first sweep (a whole file),
about 203 thousand for the second (a few functions of it), 175 and 115 thousand for the two
verifiers. The scope shrank between the sweeps and the cost did not; both reviewers said they did
the pre-read of older reports by search, not in full.

## The 19 observations

| # | Observation | Outcome |
|---|---|---|
| 1 | Verify-fix checks the instance, not the class: a fix held through two rounds and the same defect stood on a sibling branch ten lines above | Adopted as text: a step before blast radius, a line in the output, siblings named in the sweep's fix approach |
| 2 | Nothing says what happens after a `RISK`; the Low items were fixed and shipped unread | Adopted as text |
| 3 | A guard added with a fix has no proof of its own; one held an assertion that passed either way | Adopted as text: run once without the fix |
| 4 | "No helper script" does not say whether a one-off read-only command is one | Adopted as text |
| 5 | Reproduction files renamed at the fix made every index entry `inconclusive` | Adopted as text: one name from the start |
| 6 | `status: open` after a fix read as a defect to the verifier | Adopted as text |
| 7 | "Zone" and "scope" are one word for two things; lines of the zone outside the asked functions went to "out of zone" | Adopted as text: zone is the registry row, scope is what the run reads |
| 8 | "Out of zone" judged by impression | Adopted as text: checked against the Scope list |
| 9 | A zone slug that is inside another's | Fixed in `sweep_status.py` with a test |
| 10 | `FALSE POSITIVE` is the wrong name for a true candidate with no adversary; four that day | Deferred: a fifth verdict |
| 11 | The six-field gate does not fit a defect of labels (an output that says more than its predicate supports); the session was inconsistent and the text allowed it | Deferred: a second form of the gate |
| 12 | A reproduction on input set by hand inside the test reads "ran, fails as expected" like any other | Deferred: a third proof status |
| 13 | Findings kept open by the owner until a named event are rechecked at every run | Deferred: a status `deferred` with `until` |
| 14 | Severity anchors assume tenants, logins and money | Adopted as text: anchors for a tool with one operator |
| 15 | The reviewer's cost is fixed, not proportional to the scope | Deferred: a per-zone digest as the pre-read |
| 16 | A recheck with nothing read still needs a report | Deferred |
| 17 | The log written by hand loses `where` | Adopted as text |
| 18 | Nothing checks the `Commit:` line; a wrong hash was written and corrected by the author | Adopted as text for the by-hand edition; with the scripts, `check_citations.py` already says when the commit is not in the clone |
| 19 | The yield has an unclear denominator, and a second run on the same day does not fit the registry cell | Deferred, with 10 |

## What the session said should stay

The six-field gate (it removed a candidate that would have been a Medium the day before); never
the same verifier for the next round (round 2 caught a round-1 problem that had only moved); a
verdict per group (one `BROKEN` did not hide seven others); run or read on every claim; recheck
with the guard first (no `inconclusive` was taken for `fixed`).

## Deferred, as one design

Seven observations change the vocabulary of the record or the script that reads it, and they
depend on each other, so they go in together as a minor version with its own evaluation round:

- **Verdicts and yield (10, 19).** A verdict for a true candidate with no adversary, outside the
  yield, with the denominator defined as candidates that passed the gate.
- **The gate for labels (11).** Who is misled, by which output, towards which decision, and which
  control should have prevented it.
- **Proof status (12).** "Ran on simulated input", with what was set by hand, and a ceiling on
  the severity it can carry alone.
- **Status (13).** `deferred` with `until`, listed apart by the recheck and not run.
- **Cost and paperwork (15, 16).** A per-zone digest of what was closed as the only mandatory
  pre-read, and a recheck with nothing read as a registry line plus the log.

Each touches `check_report.py`, `findings.py` or `sweep_status.py`, the references and the
evaluations at once. The digest also needs a run that shows closed findings do not come back.
