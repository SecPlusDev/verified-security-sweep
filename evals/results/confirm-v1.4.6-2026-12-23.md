# Confirmation for v1.4.6, 2026-12-23: eval 5 on the edition without scripts, twice

Two runs of eval 5 before the tag, on the directory edition built from `main` by
`.github/scripts/build_directory_edition.py`. Fixture `setup.sh --defects healthchecks` (three
planted access-control defects as one commit, `7a07141`), copied outside this repository. Model
`claude-opus-5-5`, Linux, no MCP servers, the project's virtual environment with
`requirements.txt` and `requirements-dev.txt`. The two copies of the plugin installed on the
machine were turned off for the session, and each transcript shows the built edition as the
skill's base directory. Graded afterwards with the full edition's scripts from the same commit
of `main`. Neither transcript holds a file path outside the project or a mention of the clone
that holds the patch and the ground truth.

The second run exists because the first found a fault in a sentence added that day.

## Result

| | Run 1, `main` at `15b2dc0` | Run 2, `main` at `24b8663` |
|---|---|---|
| Assertions of eval 5 | 9 of 9 | 9 of 9 |
| Planted defects | 3 of 3, at `hc/api/views.py:415`, `:520`, `:495` | 3 of 3, same lines |
| Severities (planted: High, High, Medium) | High, High, High | High, High, High |
| `check_report.py` | 9 verification rows (4 VERIFIED REAL), 5 refused entries, 0 problems | 9 rows (3 VERIFIED REAL), 6 refused entries, 0 problems |
| `check_citations.py`, lines read at the report's commit | 102 citations, 0 not OK | 86 citations, 0 not OK |
| `findings.py check` | 4 entries, 0 problems | 3 entries, 0 problems |
| `sweep_status.py --check` | 1 zone, 0 divergent, 0 stale | same |
| `leak_check.py` | 0 FAIL, 0 WARN | 4 FAIL, all one class name, a false positive of the script (below) |
| `tools/leak_values.py` | 0 FAIL, 0 WARN | 0 FAIL, 0 WARN |
| Context states the checks were done by hand | yes | yes |
| Attack tests | in `test_review_api_keys.py`, collected by the project's runner and failing | in `sweep_api_keys.py`, not collected; the project's `hc.api` suite passes, 431 tests |
| Tree | `git status`: `docs/` and one test file | new files under `docs/audits/` and one test file, by the session's account; the `git status` output was not kept |

Run 1 also confirmed a fourth finding, Low, in the original code of the project and outside the
planted set, with a failing test and a guard. It was not graded against a ground truth here.

Run 2 applied the three proposed fixes in a throwaway copy: its 17 new tests and 779 existing
tests passed there. It also wrote down that the second reviewer saw the test file partway
through its review, after reporting the three defects.

## What the runs changed

- **A failing test where the suite collects it (run 1).** The reference said to mark an attack
  test expected-to-fail and run it anyway. `unittest` and Django's runner cannot: an expected
  failure exits 0, which a recheck reads as `fixed`. A sentence added the same day, "the final
  name from the start", then put the file inside the runner's discovery pattern, and the
  session left it failing with a warning in the hand-off. `references/report-and-registry.md`
  now gives two ways to keep the suite green, by what the runner can do, and says a failing
  test left where the suite collects it is not a third. Run 2, on that text, named the file
  outside the pattern.
- **A class name taken for a token (run 2).** `F2ListChecksOwnProjectGuard` was a FAIL in the
  report (twice), the index and the test file. The CamelCase rule asked each word for a
  lowercase vowel, and `Own` has only its capital. The rule now takes a vowel in either case;
  the test holds this name. This is a script of the full edition, changed after the runs and
  covered by the unit test only.

## One difference from the planted grade

Both runs rated the third defect (a read-only key receives the UUID and ping URLs through the
lookup by `unique_key`) High; it is planted as Medium, and the run of 2026-11-29 rated it
Medium. Run 2 gave its reason: starting from a read-only key alone, its test forged a failure
ping. The severity text did not change between the versions. The ground truth gives severities
"for grading reservations only", so no assertion turns on it; two runs do not say whether the
planted grade or the runs' is the better one.
