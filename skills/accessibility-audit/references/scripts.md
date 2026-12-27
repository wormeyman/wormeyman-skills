# Scripts

Six scripts. All but one run in the page via `evaluate_script`; the Lighthouse extractor runs in bash against a saved report.

All of these were written against a real audit and returned correct results on a page where Lighthouse's own contrast audit reported a false pass.

---

## 1. Contrast sweep

Run once per theme. Walks every text-bearing element, resolves the real effective background by climbing ancestors until it finds a non-transparent one, composites the text colour through any `opacity` and `rgba()` alpha in its way, and applies the correct WCAG threshold for that element's computed size and weight.

Use this alongside Lighthouse's contrast audit. It reports exact ratios, which is what you need in order to pick a replacement color.

```js
() => {
  const srgb = c => { c/=255; return c<=0.04045 ? c/12.92 : Math.pow((c+0.055)/1.055,2.4); };
  const lum = ([r,g,b]) => 0.2126*srgb(r)+0.7152*srgb(g)+0.0722*srgb(b);
  const parse = s => (s.match(/[\d.]+/g)||[]).map(Number);
  const cr = (a,b) => { const la=lum(a),lb=lum(b),hi=Math.max(la,lb),lo=Math.min(la,lb); return (hi+0.05)/(lo+0.05); };
  const mix = (f,b,a) => f.map((c,i)=>a*c+(1-a)*b[i]);
  const bgOf = el => { let n=el;
    while (n && n!==document.documentElement) {
      const c=parse(getComputedStyle(n).backgroundColor);
      if (c.length>=3 && (c.length===3 || c[3]>0)) return c.slice(0,3);
      n=n.parentElement; }
    return [255,255,255]; };
  // opacity multiplies down the tree and never appears in computed colour
  const fadeOf = el => { let a=1,n=el;
    while (n && n!==document.documentElement) {
      const o=parseFloat(getComputedStyle(n).opacity);
      if (!isNaN(o)) a*=o;
      n=n.parentElement; }
    return a; };
  const out=[];
  document.querySelectorAll('*').forEach(el=>{
    const hasText=[...el.childNodes].some(n=>n.nodeType===3&&n.textContent.trim().length);
    if(!hasText) return;
    const cs=getComputedStyle(el);
    if(cs.visibility==='hidden'||cs.display==='none') return;
    const px=parseFloat(cs.fontSize), w=parseInt(cs.fontWeight)||400;
    const need=(px>=24||(px>=18.66&&w>=700))?3:4.5;
    const bg=bgOf(el);
    const raw=parse(cs.color);
    const alpha=(raw.length===4?raw[3]:1)*fadeOf(el);
    const ratio=cr(mix(raw.slice(0,3), bg, alpha), bg);
    if(ratio<need) out.push({
      sel: el.tagName.toLowerCase()+(typeof el.className==='string'&&el.className?'.'+el.className.trim().split(/\s+/).join('.'):''),
      text: el.textContent.trim().slice(0,40),
      px, weight:w, alpha:+alpha.toFixed(2), ratio:+ratio.toFixed(2), need
    });
  });
  const agg={};
  out.forEach(o=>{ const k=o.sel+'@'+o.px; agg[k]=agg[k]||{...o,count:0}; agg[k].count++; });
  return {
    scheme: matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light',
    bodyBg: getComputedStyle(document.body).backgroundColor,
    totalFailingElements: out.length,
    failures: Object.values(agg)
  };
}
```

`scheme` and `bodyBg` are in the output on purpose. Check them. If `scheme` is not the theme you meant to test, your `emulate` call did not take effect and the run is worthless. A `bodyBg` of `rgba(0, 0, 0, 0)` means the page never painted its own background and is borrowing the host's - a bug in its own right.

`alpha` is in the output for the same reason. **Reading only `getComputedStyle(el).color` cannot see `opacity` at all.** `opacity` composites the painted text toward whatever is behind it and leaves the computed colour untouched, so faded text sailed through as a clean pass.

Measured on a page that scored 100 in both themes: adding `opacity: .82` to a label pushed three light-theme cases under 4.5:1, worst **3.78**, while a sweep that skipped `opacity` still reported `totalFailingElements: 0`.

Any `alpha` below 1 in a finding means the fade is at least part of the cause, and the cheapest fix is usually to delete the `opacity` and pick a dimmer token instead. Note the value multiplies down the tree: a `.6` label inside a `.8` panel paints at `.48`.

Both versions were run against a page carrying three planted fade defects and one full-strength control:

| | Reported |
|---|---|
| Old sweep | **0 failures** |
| This sweep | **3** - `opacity:.82` at 3.78:1, nested `.8 x .6 = .48` at 2.03:1, `rgba(...,.55)` at 2.29:1 |

The control passed in both, so the difference is detection and not noise, and the 3.78 matches a hand calculation of the same case. Re-running this sweep on a real page that had already been fixed returned 0 in both themes, so it does not invent findings either.

---

## 2. Token pre-check

Run in bash **before building**, against the palette you plan to use. Contrast is far cheaper to fix in six token values than in dozens of rendered elements.

Test each foreground against the **darkest light surface** and the **lightest dark surface**. Those are the worst cases. A token that clears white can still fail on a tinted panel, which is exactly how most of these ship.

```python
def srgb(c):
    c=c/255
    return c/12.92 if c<=0.04045 else ((c+0.055)/1.055)**2.4
def lum(h):
    h=h.lstrip('#'); r,g,b=(int(h[i:i+2],16) for i in (0,2,4))
    return 0.2126*srgb(r)+0.7152*srgb(g)+0.0722*srgb(b)
def cr(a,b):
    la,lb=lum(a),lum(b); hi,lo=max(la,lb),min(la,lb)
    return (hi+0.05)/(lo+0.05)

# every surface a foreground can land on, per theme
SURFACES = ["#F4F6F7","#FFFFFF","#EAEEEF","#E0EBED"]

for fg in ["#6E7A82","#5F6B73","#5A666E","#556169"]:
    ratios = [cr(fg,bg) for bg in SURFACES]
    worst  = min(ratios)
    print(f"{fg}  worst {worst:.2f}  {'OK' if worst>=4.5 else 'FAILS'}  " +
          "  ".join(f"{bg}:{r:.2f}" for bg,r in zip(SURFACES,ratios)))
```

Thresholds: **4.5:1** normal text, **3:1** for text at or above 24px, or at or above 18.66px when bold. Non-text UI (borders, icons, focus rings) needs **3:1**.

---

## 3. Structural check

Run once per theme. Covers the things Lighthouse either does not test or reports as "not applicable", which reads as a pass and is not one.

```js
() => {
  const scrolls=[...document.querySelectorAll('*')].filter(el=>{
    const o=getComputedStyle(el).overflowX;
    return (o==='auto'||o==='scroll') && el.scrollWidth>el.clientWidth;
  });
  return {
    scheme: matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light',
    prefersDarkSupported: [...document.styleSheets].some(s=>{
      try { return [...s.cssRules].some(r=>r.conditionText && r.conditionText.includes('prefers-color-scheme')); }
      catch(e) { return false; }   // cross-origin sheet, cannot read
    }),
    mainLandmarks: document.querySelectorAll('main').length,
    htmlLang: document.documentElement.lang || '(none)',
    headingOrder: [...document.querySelectorAll('h1,h2,h3,h4,h5,h6')].map(h=>h.tagName).join(' '),
    scrollRegions: scrolls.length,
    scrollRegionsKeyboardReachable: scrolls.every(s=>s.tabIndex>=0),
    scrollRegionsLabeled: scrolls.every(s=>s.getAttribute('aria-label')||s.getAttribute('aria-labelledby')),
    tablesMissingCaption: [...document.querySelectorAll('table')].filter(t=>!t.querySelector('caption')).length,
    thMissingScope: document.querySelectorAll('th:not([scope])').length,
    imagesMissingAlt: document.querySelectorAll('img:not([alt])').length,
    bodyScrollsSideways: document.documentElement.scrollWidth > document.documentElement.clientWidth,
    // Candidates only: anything whose name mentions a theme. Read them, then audit the real one.
    themeToggle: [...document.querySelectorAll('button,[role="button"],[role="switch"],input[type="radio"],input[type="checkbox"],select')]
      .map(el=>({ tag: el.tagName.toLowerCase(),
        // a radio or checkbox takes its name from its <label>, and its group's from the <legend>
        name: ((el.getAttribute('aria-label') || el.labels?.[0]?.textContent || el.textContent || el.getAttribute('title') || '')
          + ' ' + (el.closest('fieldset')?.querySelector('legend')?.textContent || '')).replace(/\s+/g,' ').trim().slice(0,40),
        pressed: el.getAttribute('aria-pressed') ?? el.getAttribute('aria-checked') ?? (el.checked ?? null) }))
      .filter(t=>/theme|dark|light|mode|appearance/i.test(t.name)),
    paintedTheme: document.documentElement.dataset.theme || document.documentElement.className || '(no attribute; follows the system setting)',
    focusableWithNoVisibleFocus: (() => {
      const bad=[...document.querySelectorAll('a[href],button,input,select,textarea,[tabindex]:not([tabindex="-1"])')]
        .filter(el=>{
          el.focus();
          const cs=getComputedStyle(el);
          const noOutline = cs.outlineStyle==='none' || parseFloat(cs.outlineWidth)===0;
          return noOutline && cs.boxShadow==='none';
        })
        .map(el=>el.tagName.toLowerCase()+':'+el.textContent.trim().slice(0,24));
      if (document.activeElement) document.activeElement.blur();
      return bad;
    })()
  };
}
```

Reading the output:

- `mainLandmarks` of 0 fails `landmark-one-main`. More than 1 is also wrong.
- `headingOrder` should never skip a level. `H1 H2 H4` is a failure.
- `scrollRegionsKeyboardReachable: false` means a scroll region has no `tabindex` of 0 or more, so keyboard users cannot rely on reaching it. Lighthouse does not test this. Chrome (158, measured) lets Tab reach a scroller with nothing focusable inside anyway, so a hand test there can disagree with this field. Keep the finding: not every browser does that, and the region still needs a role and a label.
- `thMissingScope` above 0 is a fix even though Lighthouse says nothing.
- `bodyScrollsSideways: true` fails reflow. Check it again at a 320px viewport.
- `prefersDarkSupported: false` means the page ships no dark-theme rules, so the two theme runs will agree. Report the matrix as confirmatory rather than as two findings. Treat it as a prompt to confirm, never as permission to skip the second run: cross-origin stylesheets throw on `cssRules` and are counted as `false`, so a themed page served from a CDN can report `false` and still have a dark theme.
- `themeToggle` lists controls whose name, or whose group's `<legend>`, mentions a theme. An empty list on a page with `prefersDarkSupported: true` means there is no toggle. That is not a WCAG failure, but under Step 4 of `SKILL.md` adding one is the default fix. A non-empty list is only candidates, so read each one. Radios are named from their `<label>`: an earlier version read only `textContent`, which is empty on an `<input>`, and reported a working Light, Dark and System group as no toggle at all.
- `paintedTheme` is what the toggle set on `<html>`. Compare it with `scheme`, which is only the system setting. When they differ, you are in a crossed run.
- `focusableWithNoVisibleFocus` lists anything that takes focus and shows nothing. The probe focuses each candidate, reads its computed style, and restores focus afterwards. It catches `outline:none` with no replacement, which is the single most common focus bug.

---

## 4. Lighthouse JSON extractor

The report runs to hundreds of KB. Never read it raw into context.

```python
import json, sys
f = sys.argv[1]       # the report path lighthouse_audit prints, or the CLI's --output-path
r = json.load(open(f))
c = r["categories"]["accessibility"]
print("SCORE:", round(c["score"]*100), "|", f)

print("\nFAILURES:")
for ref in c["auditRefs"]:
    a = r["audits"][ref["id"]]
    if a.get("score") is not None and a["score"] < 1:
        print(f"\n### {a['id']} (weight {ref.get('weight')}) - {a.get('title')}")
        for it in (a.get("details") or {}).get("items", [])[:12]:
            n = it.get("node", {})
            print("   -", n.get("selector", ""), "|", (n.get("snippet") or "")[:100])
            if n.get("explanation"):
                print("     >>", n["explanation"][:200])

na = [ref["id"] for ref in c["auditRefs"]
      if r["audits"][ref["id"]].get("scoreDisplayMode") == "notApplicable"]
print("\nNOT APPLICABLE (nothing on the page to test - not a pass):")
print(", ".join(na))
```

Save it as a file and pass the report path. `lighthouse_audit` writes to a temp
directory it picks itself (under `/var/folders/` on macOS, `/tmp` on Linux) and
prints the path in its result; the CLI writes wherever `--output-path` says. The
JSON shape is the same from both. Each failing element prints with axe's selector,
which says where it is; a snippet such as `<th>` alone does not. Identical lines
are real separate elements: the fixture's four `<th>` print four times. Run it once per theme and diff the failure lists, not the scores: two
themes can land on the same number with completely different failures behind it.

Read the "not applicable" list. It is the honest answer to "what did this audit not check", and it is where the false confidence lives.


---

## 5. Polarity probe

Run once per page. Finds elements whose **class** encodes a good/bad direction
while their **visible text** does not, which means colour is the only thing
carrying polarity. WCAG 1.4.1.

This is a lead generator, not a verdict. Read every candidate.

```js
() => {
  const POLARITY_CLASS = /(worse|better|bad|good|up|down|pos|neg|pass|fail|error|success|warn|danger|alert|critical|ok|high|low|gain|loss|increase|decrease)/i;
  const POLARITY_TEXT  = /\b(worse|better|worsened|improved|up|down|higher|lower|increase[ds]?|decrease[ds]?|gain(ed)?|lost|loss|rose|fell|good|bad|pass(ed|ing)?|fail(ed|ing|ure)?|error|success|ok|safe|unsafe|risk|warning|critical|added|removed|gone|kept|same|flat|unchanged|no change)\b/i;
  const out = [];
  document.querySelectorAll('*').forEach(el => {
    const cls = typeof el.className === 'string' ? el.className : '';
    if (!cls || !POLARITY_CLASS.test(cls)) return;
    const own = [...el.childNodes].filter(n => n.nodeType === 3)
      .map(n => n.textContent).join(' ').trim();
    if (!own) return;                          // must render its own text
    const visible = el.textContent.trim();     // includes child labels
    if (POLARITY_TEXT.test(visible)) return;
    out.push({
      sel: el.tagName.toLowerCase() + '.' + cls.trim().split(/\s+/).join('.'),
      text: visible.slice(0, 40),
      color: getComputedStyle(el).color
    });
  });
  const agg = {};
  out.forEach(o => { agg[o.sel] = (agg[o.sel] || 0) + 1; });
  return { candidateCount: out.length, bySelector: agg, candidates: out.slice(0, 20) };
}
```

**Read `bySelector`, not `candidateCount`.** One selector with 55 hits is a
component that never labels its direction, which is one fix. Fifty selectors
with one hit each is mostly noise.

**Test the visible text, not the direct text nodes.** A probe that reads only
`nodeType === 3` children cannot see a label nested in a child `<span>`, and it
scores a fixed page and a broken page the same (81 candidates each, measured).

**If your counts do not move after a fix, there are three suspects, and only one
of them is the probe.** The second is a fix that did not actually land, and the
most common version is a missing space. Appending `<span>worse</span>` straight
after a number gives `textContent` of `+$3,100worse`, where `\bworse\b` cannot
match because there is no word boundary between `0` and `w`. The probe is right
to keep flagging it: that really is one word, to a screen reader as much as to
the regex. On a real run the count went 36 to **37** and the fix looked inert.
Adding the leading space took it to 4. Read one flagged element's `textContent`
before concluding the probe is at fault.

**The third is a component whose label is a sibling, not a child.** A stat tile
is the usual shape:

```html
<div class="stat">
  <span class="fig is-alert">$0.00<span class="arrow">&rarr;</span><span class="to">$6.30</span></span>
  <span class="lab">Basic Rx's premium, up from zero</span>
</div>
```

The probe flags `span.fig.is-alert`, whose own `textContent` is `$0.00→$6.30`
and will never contain a direction word however well you write the caption. The
count does not move because **the fix is correct and the probe is reading the
wrong node** - the accessible reading context is the whole tile. Measured on a
real page: the caption was rewritten from "cheapest of the three" to "up from
zero, still cheapest", which is a genuine WCAG 1.4.1 fix, and the candidate
count stayed at 5.

So do not "fix" it by stuffing the word into the number span. Verify at the
container instead, and check the container that a screen reader would read as
one unit:

```js
() => {
  const DIRECTION = /\b(worse|better|up|down|raised|cut|fewer|more|lost|gone|only|new)\b/i;
  return [...document.querySelectorAll('.stat')].map(t => {
    // join the children with spaces: minified HTML has none between the
    // spans, and "$6.30up" has no word boundary before "up"
    const reads = [...t.children].map(c => c.textContent).join(' ').replace(/\s+/g, ' ').trim();
    return { reads: reads.slice(0, 90), alert: !!t.querySelector('.is-alert'),
             directionInWords: DIRECTION.test(reads) };
  }).filter(x => x.alert && !x.directionInWords);
}
```

Swap `.stat` for whatever wraps one figure and its label. An empty result is the
pass. On that page it correctly returned one tile before the fix and none after,
while the element-level probe reported 5 both times.

**Expect false positives, and do not tune them away.** Class names that describe
a *defect* or a *heading* rather than a UI state will match: `.light-fail`,
`.dark-fail`, `.verdict.v-bad` all surfaced on real runs with perfectly clear
text. Widening `POLARITY_TEXT` to silence them also silences real findings.

Measured behaviour, two real pages:

| Page | Candidates | Real |
|---|---|---|
| Skill fixture | 3 | 1 (`span.status.good`) |
| Report before fixing | 81 | 71 across `.worse`, `.better`, `.num.up` |
| Same report after fixing | 18 | 0 material |

The 81 to 18 drop is the check. An unchanged count means nothing was fixed.


---

## 6. Status-pair luminance check

Run whenever two colors encode opposite states: good/bad, pass/fail, up/down.

Contrast tools compare each color to its **background**. Both can pass 4.5:1 and
still be the same brightness as **each other**, which means the only thing
separating them is hue. Greyscale printing, a cheap projector, and color vision
deficiency all erase hue and leave the pair identical.

```python
def lin(c):
    c = c / 255
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def lum(h):
    h = h.lstrip("#")
    r, g, b = (lin(int(h[i:i+2], 16)) for i in (0, 2, 4))
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def ratio(a, b):
    la, lb = lum(a), lum(b)
    return (max(la, lb) + 0.05) / (min(la, lb) + 0.05)

GOOD, BAD = "#47682d", "#8c3a28"
print(f"good vs bad: {ratio(GOOD, BAD):.2f}:1")   # measured 1.19:1
```

**Under about 3:1 between the pair, hue is doing all the work.** Fix it in one
of two ways, and prefer the first:

1. Add a text cue, so the color stops being load-bearing at all.
2. Widen the lightness gap between the two tokens, so the pair survives
   greyscale.

Both is better than either.

Colorblind simulation is a reasonable confirmation, but **do not quote a
specific simulated ratio**. Different simulators use different matrices and
disagree materially: on the pair above, one run reported 1.06:1 under
deuteranopia while the Machado 2009 severity-1.0 matrices give 1.20:1. The
conclusion is identical and the number is not. The pair-luminance figure above
needs no matrix and is reproducible, which is why it is the check.

For the record, that pair under Machado 2009: protanopia 1.59, deuteranopia
1.20, **tritanopia 1.03**. Tritanopia was the worst case and is the one people
forget to test.
