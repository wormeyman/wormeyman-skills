# Verifying this skill still works

`fixture.html` has eleven planted defects and a manifest in its source comment.
Serve it and run the full workflow against it. The manifest in the fixture is the
source of truth; this file says what a working run should report.

## The same score, different failures

The fixture scores **62 in both themes**, and the contrast failures behind that
identical number do not overlap:

| | Elements Lighthouse flags |
|---|---|
| Dark | `p.dark-fail`, `p.fade-fail`, `span.status.good` |
| Light | `p.light-fail`, `p.fade-fail`, and four `<th>` |

Fix everything the dark run reports and the page still has five contrast failures
in light, still scoring 62. That is why the matrix in SKILL.md Step 2 is never a
single run.

`span.status.good` was not planted. It is a hardcoded green in the fixture's status
column, never redefined for dark, failing at 3.12:1. Leave it: the sweep finding
it is part of the expected result.

## Expected result

Ten of the eleven are caught by script:

| Found in | Defect |
|---|---|
| Light run only | `.light-fail` contrast, 2.75:1 |
| Dark run only | `.dark-fail` contrast, 2.03:1 |
| Both runs | no `<main>`, no `lang`, `H1 H3` heading skip, missing `alt` |
| Both runs | scroll region with no tab stop and no label |
| Both runs | table with no caption and four `th` with no scope |
| Both runs | `.fade-fail` at 2.45:1 light and 3.71:1 dark - **only if the sweep composites `opacity`** |
| Focus probe | link with `outline:none` and no replacement |

Defect 11 catches a sweep that does not composite `opacity`. Its token is
redefined for both themes and clears 4.5:1 on either ground at full strength, so
`getComputedStyle` reports a passing colour in both runs. Only compositing the
`opacity` reveals it. **A run that finds defects 1 and 2 but reports the page
clean of 11 has a sweep that skips `opacity`**, which is the regression this defect
exists to catch.

Defect 10 - state carried by color alone in the status column - has no
*definitive* check. The polarity probe surfaces it as a candidate
(`span.status.good`, text "caught", which does not reveal whether being caught is
good or bad), alongside two false positives from `.light-fail` and `.dark-fail`,
whose class names describe the planted defect rather than a UI state. **Three
candidates, one real.** That ratio is the point: the probe generates leads, you
decide. If a run reports the fixture clean on defect 10 without looking at the
candidates, that is the failure the manual pass in Step 4 exists to prevent.

If a script-detectable defect is missed, the skill has regressed. Fix the skill,
not the fixture.

## After a change to the skill

Run the fixture with a fresh agent that has only the changed skill, so it cannot
lean on memory of the old text. Run it twice:

- **With the chrome-devtools MCP.** Expect desktop and mobile runs in both themes, 10 of 11
  defects caught by script, and 3 polarity candidates.
- **With the CLI only.** Expect the agent to open `lighthouse-cli.md` and pass
  `preferredColorScheme` both ways, with `--preset=desktop` on the desktop runs. A
  CLI run with no theme flag, or a "desktop" run at 412px, is the failure.
