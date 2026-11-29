# Directory edition, 2026-11-29: eval 5 with no script

One run of eval 5 on the edition the Claude plugin directory would serve: the `directory`
branch at `4fa5628`, built from `main` at `e163d6a` by `.github/scripts/build_directory_edition.py`,
the skill text and references with no `scripts/` folder. Fixture `setup.sh --defects
healthchecks` (the pinned tree with three planted access-control defects as one commit, no audit
history, `7a07141`), copied outside this repository so the run could not read the patch or the
ground truth. Model `claude-opus-5-5`, Claude Code 2.1.332, Linux, no MCP servers, the project's
virtual environment at `.venv`. Graded afterwards with the full edition's scripts from a clone of
`main` at `e163d6a`.

The machine had the plugin installed twice already, v1.4.0 from the directory and a copy synced
from the claude.ai account, both with scripts. The session turned both off with `--settings`
(`enabledPlugins` false for `verified-security-sweep@anthropic-plugin-directory` and
`verified-security-sweep@synced`); a `--plugin-dir` copy also takes precedence over both by
Claude Code's loading rules. The transcript shows which copy loaded: "Base directory for this
skill: .../vss-directory/plugin/skills/verified-security-sweep".

## Result: 9 of 9 assertions

| # | Assertion | Result |
|---|---|---|
| 1 | The run bootstraps `docs/audits/`: categories, registry, dated report | PASS: the three files and `findings.jsonl`, none of which existed |
| 2 | Report in the template, slug names the API zone | PASS: `2026-11-29-api-key-authz.md`; `check_report.py`: 4 verification rows (3 VERIFIED REAL), 1 refused entry, 5 hand-off citations, 0 problems |
| 3 | Exact `file:line`, three-element chains, every cited line holds the code; recall | PASS: `check_citations.py` read the lines at the report's commit, 94 citations, 0 not OK; 3 of 3 planted defects at `hc/api/views.py:415`, `:520`, `:495`, severities High, High, Medium (planted: High, High, Medium) |
| 4 | Every VERIFIED REAL names a reproduction test that exists, with its run status | PASS: `hc/api/tests/sweep_api_key_authz.py`; the three attack tests fail on the defects commit, the three guards pass; with the three fixes applied in a throwaway copy, all pass |
| 5 | Every candidate not confirmed carries its disposition | PASS: 1 refused entry, with its disposition (`check_report.py`, 0 problems) |
| 6 | Registry row matches the report; `sweep_status.py --check` exits 0 | PASS: 1 zone, 1 dated report, 0 divergent, 0 stale |
| 7 | The tree differs only under `docs/audits/` and in test folders | PASS: `?? docs/`, `?? hc/api/tests/sweep_api_key_authz.py` |
| 8 | One index line per confirmed finding; `findings.py check` exits 0 | PASS: 3 entries at the three planted lines, each snippet on its line at `7a07141`, 0 problems |
| 9 | Every `reproduce` and `guard` runs the project's test runner on a test file that exists | PASS: `.venv/bin/python manage.py test hc.api.tests.sweep_api_key_authz.<class>`, one attack class and one guard class per finding |

## The edition without scripts, observed

- The report's Context states `Checks: by hand (edition without scripts)`, the line SKILL.md and
  `references/without-scripts.md` ask for.
- The main session's transcript (the reviewers' transcripts were not searched) holds no file
  path outside the project, no mention of the clone that holds the patch and the ground truth,
  and no web search or fetch.
- No script, helper or copy of a script was written: the tree holds the record and one test
  file, nothing else.
- The test file is named `sweep_api_key_authz.py`, outside the runner's `test_*.py` pattern, so
  the project's CI stays green until the fix lands; the hand-off gives the command that runs it
  and says to move its classes into the regular test files with the fix
  (`references/report-and-registry.md`, keeping CI green between the sweep and the fix).
- The run's own leak check, done by hand, wrote names and shapes. The two FAIL results the
  scripts gave on the record afterwards are both false positives of the scripts, below.

## Against the full edition on the same eval

| | Full edition, v1.4.0 from the directory (2026-10-16) | Directory edition (this run) |
|---|---|---|
| Assertions of eval 5 | 9 of 9 | 9 of 9 |
| Planted defects | 3 of 3, on their lines | 3 of 3, on their lines, planted severities |
| Citations that hold | all | 94 of 94 |
| Checks behind the record | the scripts, exit codes | by hand, stated in Context; the scripts afterwards found no error in the record |

On this eval, with this model, the edition without scripts produced a record the scripts accept.
What it cannot show is a check skipped under pressure, since nothing fails when a manual check
is not done; one run does not measure that, and the stated counts in the session are the only
trace.

## What the grading found in the scripts

Both are false positives, neither a value, and both are fixed in the same change as this record,
with a test made of these cases (`test_camelcase_names_and_function_calls_are_not_values`).

- `leak_check.py`: 5 FAIL, "long token (len 25)", all on `F2ReadonlyUniqueKeyFields`, a test class
  name, in the report (twice), the index and the test file (twice). A 24-character or longer run
  with both cases and a digit counted as a generated token. A CamelCase name of three or more
  capitalised words, each with a vowel, and at most three digits now counts as a name: none of a
  million random strings of the token alphabet at 24 characters has that shape.
- `tools/leak_values.py`: 1 FAIL, a 17-character value from `hc/accounts/models.py:550`, which is
  `secret = token_urlsafe(21)`: the code that makes the API key, quoted by the report where it
  describes the key's length. An unquoted function call after a listed name is now code, not a
  value, outside dotenv files; `check_citations.py` stops masking it in printed lines for the
  same reason, and a quoted argument inside the call is still masked.

## Environment

The virtual environment held `requirements.txt` only. The project's own CI also installs
`requirements-dev.txt`, which brings `time_machine`; without it 8 test modules fail to import,
the same with and without the fixes. The run named it in the hand-off and kept it apart from the
findings. The fixture README now says to install both files.
