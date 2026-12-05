# Running Lighthouse from the CLI

`lighthouse_audit` needs the chrome-devtools MCP. When you do not have it - CI, a
git hook, a headless box - the CLI does the same job:

```bash
npx -y lighthouse@latest "$URL" \
  --only-categories=accessibility \
  --output=json --output-path=./report-desktop-light.json \
  --chrome-flags="--headless=new --blink-settings=preferredColorScheme=1" \
  --preset=desktop --quiet
```

**Without `--preset=desktop` the CLI emulates a phone** (412x823, measured on
Lighthouse 13.7.0). So that flag makes the desktop runs, and leaving it off makes
the mobile runs. Run all four: desktop and mobile, each with
`preferredColorScheme=1` and `=0`. `--output-path` needs a path Lighthouse can
write to from its own working folder; an absolute path is safest.

Feed each report straight to the extractor in `scripts.md`.

## The default theme is dark

Almost nobody expects that. A single `npx lighthouse` run with no theme flag
audits the dark half and reports a number that reads like the whole answer.
Measured on Lighthouse 13.4.1 with `--headless=new`, against a page built to fail
contrast only in dark:

| `--chrome-flags` | Painted | Score |
|---|---|---|
| *(none)* | **dark** | 84 |
| `--blink-settings=preferredColorScheme=0` | **dark** | 84 |
| `--blink-settings=preferredColorScheme=1` | light | 100 |
| `--blink-settings=preferredColorScheme=2` or `=3` | light | 100 |
| `--force-dark-mode` | **dark** | 84 |

So the enum is `0=dark, 1=light`, and anything above clamps to light. Every dark
run painted the page's *own* `@media (prefers-color-scheme: dark)` colours, so
these set the real media query rather than Chrome's auto-darkening. **Always pass
the flag explicitly**, both themes, rather than leaning on a default that is not
what you would guess and is free to change.

This inverts the usual advice. [lighthouse-ci#1022](https://github.com/GoogleChrome/lighthouse-ci/issues/1022)
is the canonical thread on testing dark mode, and it closed without a working
answer - `Sec-CH-Prefers-Color-Scheme`, `--force-dark-mode` and
`--enable-features=WebContentsForceDark` were all reported as no-ops. It was
written when dark was the hard one to reach. Today dark is free and **light** is
the one you have to ask for. Do not follow that thread's advice; measure instead.
`WebContentsForceDark` in particular is Chrome repainting a light page by
algorithm, which is not the dark theme your users see.

## A true 320px run

For reflow, the CLI takes the width directly, which is more reliable than
resizing a window:

```bash
--screenEmulation.mobile --screenEmulation.width=320 \
  --screenEmulation.height=800 --screenEmulation.deviceScaleFactor=2
```

Confirm it landed rather than assuming - the report records what was used:

```python
json.load(open("report.json"))["configSettings"]["screenEmulation"]["width"]   # 320, not 412
```

## Steps 3 and 4 without the MCP

The contrast sweep, structural check and probes in `scripts.md` run inside the
page, and the Lighthouse CLI cannot run script there. The closest stand-in that
worked (2026-12-04): start Chrome headless with the same `--blink-settings` flag
and `--remote-debugging-port`, open the page over the Chrome DevTools Protocol,
run each script with `Runtime.evaluate`, and set 320px with
`Emulation.setDeviceMetricsOverride`. Node's built-in `WebSocket` is enough; no
package is needed. Say in the report that the scripts ran in a second browser
with the same flag, not inside the Lighthouse run.

## MCP or CLI

**Keep the MCP for the matrix when you have it.** The CLI cannot run script in
the page, so while it can prove the viewport it used, it cannot prove which
theme it actually painted - there you are trusting a flag. With `emulate` plus
the contrast sweep you read `matchMedia` back in the `scheme` field and catch an
emulation call that silently did not take. Use the CLI for CI, for viewport
precision, and when there is no MCP; use the MCP when you need the run to prove
what it tested.

## A 0 that is not a score

A run reporting 0 in every category, with 0 passed *and* 0 failed, measured
nothing (SKILL.md Step 2). Live sites behind a WAF or CDN throw this: a real audit
of a production WordPress site returned `ERRORED_DOCUMENT_REQUEST` with a 403 on
the first attempt and scored 96 on an immediate retry, with no change to anything.
Check `runtimeError` in the JSON and retry before concluding anything.
