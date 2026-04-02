# Website Auditor — Project Spec

## Overview

A two-agent maker-checker pipeline that audits websites and produces a
self-contained HTML report matching the Freerange Creatives visual design system.

**Phase 1 scope:** PageSpeed Insights (mobile + desktop) only. Architecture is
designed to accept additional data sources in later phases.

---

## Architecture

```
User supplies URL
      ↓
Auditor Agent
  - calls check_pagespeed() for mobile
  - calls check_pagespeed() for desktop
  - sends raw data to Claude
  - returns structured audit JSON
      ↓
Reviewer Agent
  - receives audit JSON
  - sends to Claude with reviewer system prompt
  - returns verdict + flags + amended report JSON
      ↓
Report Generator
  - merges audit JSON + reviewer JSON
  - renders self-contained HTML file
  - saves to /reports/
```

---

## File Structure

```
Auditor/
├── main.py               # Entry point — orchestrates the full pipeline
├── auditor_agent.py      # Calls tools, sends to Claude, returns audit JSON
├── reviewer_agent.py     # Receives audit JSON, returns reviewed JSON
├── tools.py              # check_pagespeed() and any future data-source tools
├── report.py             # Renders final HTML file from reviewed JSON
├── SPEC.md               # This file
└── reports/              # Output folder — auto-created on first run
```

---

## Environment Variables

```
ANTHROPIC_API_KEY      — Anthropic API key
PAGESPEED_API_KEY      — Google PageSpeed Insights API key
```

Load both from environment using `os.environ`. Raise a clear error at startup
if either is missing.

---

## Dependencies

```
anthropic>=0.25.0
httpx>=0.27.0
python-dotenv>=1.0.0
```

No other dependencies. Do not use BeautifulSoup, Playwright, or LangChain.

---

## main.py

Entry point. Accepts a URL as a CLI argument.

```
python main.py https://example.com
```

Flow:
1. Validate URL argument is present
2. Call `run_auditor(url)` → returns `audit_report` dict
3. Call `run_reviewer(audit_report)` → returns `reviewed_report` dict
4. Call `save_report(url, reviewed_report)` → returns output file path
5. Print summary to console and the output path

---

## tools.py

### `check_pagespeed(url: str, strategy: str, api_key: str) -> dict`

Calls the PageSpeed Insights API v5 and returns a trimmed dict of only the
fields the auditor agent needs. Strip everything else — the raw API response
is enormous and will waste context.

**API endpoint:**
```
GET https://www.googleapis.com/pagespeedonline/v5/runPagespeed
  ?url={url}
  &strategy={mobile|desktop}
  &category=PERFORMANCE
  &category=SEO
  &category=ACCESSIBILITY
  &category=BEST_PRACTICES
  &key={api_key}
```

**Return shape:**
```json
{
  "url": "https://example.com",
  "strategy": "mobile",
  "scores": {
    "performance": 61,
    "seo": 82,
    "accessibility": 87,
    "best_practices": 73
  },
  "core_web_vitals": {
    "fcp": { "value": "2.7s", "score": "fail" },
    "lcp": { "value": "30.7s", "score": "fail" },
    "tbt": { "value": "210ms", "score": "fail" },
    "cls": { "value": "0", "score": "pass" },
    "speed_index": { "value": "7.4s", "score": "fail" }
  },
  "failed_audits": [
    {
      "id": "audit-id",
      "title": "Human readable title",
      "description": "What this means",
      "score": 0.0
    }
  ],
  "opportunities": [
    {
      "id": "render-blocking-resources",
      "title": "Eliminate render-blocking resources",
      "savings_ms": 450
    }
  ],
  "diagnostics": [
    {
      "id": "uses-optimized-images",
      "title": "Efficiently encode images",
      "description": "Optimised images load faster and consume less data"
    }
  ]
}
```

Score thresholds for `core_web_vitals[x].score`:
- FCP: pass <1.8s, needs-work <3s, fail ≥3s
- LCP: pass <2.5s, needs-work <4s, fail ≥4s
- TBT: pass <200ms, needs-work <600ms, fail ≥600ms
- CLS: pass <0.1, needs-work <0.25, fail ≥0.25
- Speed Index: pass <3.4s, needs-work <5.8s, fail ≥5.8s

Only include audits where `score < 0.9` in `failed_audits`.
Only include opportunities where `savings_ms > 0`.

---

## auditor_agent.py

### `run_auditor(url: str) -> dict`

1. Call `check_pagespeed(url, "mobile", api_key)` → `mobile_data`
2. Call `check_pagespeed(url, "desktop", api_key)` → `desktop_data`
3. Build `raw_data = { "url": url, "mobile": mobile_data, "desktop": desktop_data }`
4. Send to Claude with the auditor system prompt
5. Parse and return the JSON response

**Auditor system prompt:**

```
You are a professional website performance and SEO auditor. You will be given 
raw PageSpeed Insights data for both mobile and desktop versions of a website.

Your job is to analyse this data and produce a structured audit report as a 
JSON object. Do not include markdown fences or any text outside the JSON.

Output shape:

{
  "url": "...",
  "audited_at": "ISO 8601 timestamp",
  "overall_score": <average of all 8 category scores, 0-100>,
  "summary": "3-4 sentence plain-English assessment of the site's overall health",
  "mobile": {
    "scores": { "performance": 0-100, "seo": 0-100, "accessibility": 0-100, "best_practices": 0-100 },
    "core_web_vitals": { ...as provided in raw data... },
    "findings": ["specific finding 1", "specific finding 2"],
    "recommendations": ["actionable recommendation 1", "actionable recommendation 2"]
  },
  "desktop": {
    "scores": { ... },
    "core_web_vitals": { ... },
    "findings": ["..."],
    "recommendations": ["..."]
  },
  "critical_issues": ["issues that need urgent attention — cross-platform or severe"],
  "quick_wins": ["easy high-impact fixes that can be done quickly"]
}

Rules:
- Be specific and actionable. Reference actual metric values in findings.
- Only flag real issues. Do not pad findings with generic advice.
- critical_issues should only contain genuinely urgent problems.
- quick_wins should be genuinely quick — not major architectural changes.
- findings and recommendations arrays: 3-6 items each.
```

Parse the Claude response: strip any accidental markdown fences, then
`json.loads()`. Raise a clear error if parsing fails.

---

## reviewer_agent.py

### `run_reviewer(audit_report: dict) -> dict`

1. Receive the audit JSON from the auditor agent
2. Send to Claude with the reviewer system prompt
3. Parse and return the JSON response

**Reviewer system prompt:**

```
You are a senior quality reviewer checking a website audit report produced by 
an automated auditor agent. Your job is to independently evaluate whether the 
audit is accurate, complete, and actionable.

You will be given an audit JSON object. Evaluate it and return a reviewed 
report as a JSON object. Do not include markdown fences or any text outside 
the JSON.

Output shape:

{
  "reviewer_verdict": "pass | needs_work | fail",
  "reviewer_notes": "2-3 sentence explanation of your verdict",
  "flags": [
    {
      "severity": "high | medium | low",
      "category": "mobile | desktop | critical_issues | quick_wins | general",
      "issue": "What is wrong or missing",
      "suggestion": "What should be corrected or added"
    }
  ],
  "amended_report": { ...full audit report JSON with any corrections applied... }
}

Verdict criteria:
- pass: audit is accurate, findings are well-supported by the data, 
        recommendations are specific and actionable
- needs_work: audit has minor gaps, vague recommendations, or missed 
              findings — correctable with amendments
- fail: audit has significant errors, unsupported claims, or critical 
        omissions that undermine its reliability

Check for:
1. Are findings actually supported by the raw metric values?
2. Are recommendations specific enough to act on?
3. Are critical issues genuinely critical, or just padded?
4. Are quick wins genuinely quick?
5. Is the overall_score a reasonable reflection of the data?
6. Are there obvious issues in the data that the auditor missed?

If verdict is pass, flags array may be empty.
amended_report must always be present — if no amendments needed, copy the 
original audit report unchanged.
```

---

## report.py

### `save_report(url: str, reviewed_report: dict) -> str`

Generates a self-contained HTML file from the reviewed report and saves it to
`/reports/audit_{domain}_{timestamp}.html`. Returns the output path.

The HTML file must match the Freerange Creatives design system exactly as
specified in the HTML Design System section below. All CSS and JS is inlined —
no external files except Google Fonts and Chart.js CDN.

### `print_summary(reviewed_report: dict)`

Prints a console summary:
- URL, overall score, reviewer verdict
- Count of flags by severity
- Critical issues list
- Quick wins list

---

## HTML Design System

The output HTML must match the Freerange Creatives audit template visually.
Use this specification exactly — do not invent new components or deviate from
the colour tokens.

### Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Outfit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```
- Headings / display: `DM Serif Display`
- Body / UI: `Outfit`

### Colour tokens
```css
:root {
  --teal: #4FA3B1;
  --teal-dark: #3D8A96;
  --peach: #F2A48A;
  --pink: #E6A1A6;
  --cream: #F6F4F1;
  --white: #FFFFFF;
  --dark: #1E3A3F;
  --mid: #3D5A5E;
  --light: #7A9194;
  --border: #D6D0CA;
  --red: #C0392B;
  --amber: #E67E22;
  --green: #27AE60;
}
```

### Body & background
```css
body { font-family: 'Outfit', sans-serif; background: var(--cream); color: var(--dark); }
```
Add a fixed noise texture overlay using an inline SVG data URI with
`feTurbulence` at `baseFrequency: 0.85`, `opacity: 0.025`, `z-index: 9999`,
`pointer-events: none`.

### Layout
- All major horizontal padding: `48px` left and right
- Mobile (`max-width: 900px`): drop to `20px`
- Two-column grids collapse to single column at `max-width: 900px`

---

### Components

**Topbar**
- Sticky, `background: var(--dark)`, `border-bottom: 3px solid var(--teal)`
- Left side: logo tile (32×32px, border-radius 8px, gradient teal→peach, "FC"
  in DM Serif) + "Freerange Creatives" brand text (cream, teal span)
- Right side: report context string in uppercase tracked light text

**Hero**
- `h1` in DM Serif 40px. Audited domain name wrapped in `<em>` renders in teal
- Subtitle: Outfit 300 15px in `var(--light)`
- Decorative radial gradient orb top-right: `rgba(79,163,177,0.06)`

**Tabs**
- `border-bottom: 1px solid var(--border)`
- Inactive tab: `var(--light)`, `border-bottom: 3px solid transparent`
- Active tab: `var(--teal)`, `border-bottom: 3px solid var(--teal)`, weight 600
- Tab panels: class `tp`, hidden by default, `active` shows with fadeIn
  animation (`opacity 0 → 1`, `translateY 12px → 0`, duration 0.35s)

**Stat cards** (`.sc`)
- White bg, `border: 1px solid var(--border)`, `border-top: 3px solid var(--teal)`
- Number (`.n`): DM Serif 28px, default teal. Add `.r` for red, `.a` for amber, `.g` for green
- Label (`.l`): 10px, uppercase, letter-spacing 2px, `var(--light)`
- Grid: `repeat(auto-fit, minmax(155px, 1fr))`

**Content grid** (`.cg`)
- Two columns, gap 20px
- `.cb`: white bg, border, border-radius 10px, padding 22px
- `.cb.full`: `grid-column: 1 / -1`
- `.cb h3`: DM Serif 17px dark
- `.cb .cs`: 11px light, subtitle beneath h3

**Insight block** (`.ib`)
- Background: `linear-gradient(135deg, rgba(79,163,177,0.05), rgba(242,164,138,0.05))`
- Border: `1px solid rgba(79,163,177,0.15)`, border-radius 10px, padding 26px
- `.ib h3`: DM Serif 19px teal
- `.ii` insight items: 13.5px mid, line-height 1.7, padding-left 16px,
  peach dot bullet (`::before` pseudo, 6px circle, `var(--peach)`)
- `.ii strong`: `var(--dark)`

**Data table** (`.dt`)
- Full width, border-collapse collapse, border-radius 10px, overflow hidden
- `thead th`: `background: var(--dark)`, cream text, 10px uppercase, letter-spacing 1.5px
- `tbody td`: padding 10×14px, `var(--mid)`, bottom border rgba cream
- Even rows: `var(--cream)`. Hover: `rgba(79,163,177,0.04)`

**Badges**
- `.b-h`: red bg tint, red text
- `.b-m`: amber/peach bg tint, amber text
- `.b-c`: teal bg tint, teal text
- `.b-g`: green bg tint, green text
- Base: `padding: 2px 9px`, border-radius 4px, 9.5px, uppercase, weight 700

**Score list** (`.si` items inside `.score-list`)
- Flex row: coloured dot (`.sd`) + label (`.st`) + note (`.sn`) + status text
- `.sd.gap`: red. `.sd.partial`: amber. `.sd.ok`: green
- Bottom border between items

**Callout**
- `background: var(--peach)`, border-radius 8px, padding 14×20px, 12px text

**Action grid** (`.ac` cards)
- White bg, border, `border-top: 3px solid var(--teal)`, padding 18px
- `h4`: 13.5px weight 600 dark. `p`: 12.5px weight 300 mid

**Strength/Weakness grid** (`.sw-grid`)
- Two columns, `.sw-card` white border cards
- Card heading: DM Serif 15px with coloured dot (green for strengths, red for weaknesses)

**CTA block**
- `background: linear-gradient(135deg, var(--dark), var(--teal-dark))`
- Centered text, `h3` in `var(--peach)` DM Serif 22px
- Body text: `rgba(246,244,241,0.8)`, max-width 560px

---

### Tab structure for the PageSpeed report

**Tab 1 — Executive Summary**
- Stat row: Overall Score (amber if <90), Mobile Perf, Desktop Perf, Mobile SEO,
  Critical Issues count (red if >0), Quick Wins count (green)
- "The Story" insight block: 4 `.ii` items summarising the audit narrative
- Audit objectives: 2×2 `.cg` grid with `.cb` cards (Improve Performance,
  Fix Mobile LCP, Boost SEO Signals, Quick Wins)
- Benchmarking note: callout block with audited URL and audit timestamp

**Tab 2 — Mobile**
- Stat row: Performance, SEO, Accessibility, Best Practices scores
  (colour each by value: <50 red, 50-89 amber, ≥90 green)
- Core Web Vitals table (`.dt`): Metric / Value / Status / Meaning columns.
  Colour values by pass/needs-work/fail thresholds
- Insight block: LCP analysis and what it means
- Score list: findings as `.si` items with appropriate dot colour
- Recommendations as `.ac` action cards in a 2-col grid

**Tab 3 — Desktop**
- Same structure as Tab 2, using desktop data

**Tab 4 — Recommendations**
- Reviewer verdict banner at top:
  - `pass` → green badge + "Audit Passed Review"
  - `needs_work` → amber badge + "Amendments Suggested"
  - `fail` → red badge + "Audit Failed Review"
- Reviewer notes in an `.ib` insight block
- Flags table (`.dt`): Severity badge / Category / Issue / Suggestion columns.
  Only render if `flags.length > 0`, otherwise show a green "No flags raised" callout
- Critical issues as a score list with red dots
- Quick wins as `.ac` action cards in a 2-col grid
- CTA block at bottom

---

### Charts

Load Chart.js 4.4.1:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
```

Use a `getOrCreate(id, config)` guard so charts only initialise once, called on
tab switch and on page load.

Chart style defaults:
- Primary colour: `#4FA3B1` (teal)
- Secondary colour: `#F2A48A` (peach)
- Grid lines: `rgba(214,208,202,0.4)`
- All tick labels: Outfit 11px `#7A9194`
- Bar border-radius: 4px
- No legends unless comparing two datasets

**Charts to include:**

1. **Lighthouse Scores — Mobile** (horizontal bar, Tab 2)
   - 4 bars: Performance, SEO, Accessibility, Best Practices
   - Colour each bar individually: red <50, amber 50-89, green ≥90

2. **Lighthouse Scores — Desktop** (horizontal bar, Tab 3)
   - Same as above using desktop scores

3. **Score Comparison — Mobile vs Desktop** (grouped bar, Tab 1)
   - Two datasets side by side for each category
   - Teal = mobile, peach = desktop

---

### Data → HTML field mapping

The report generator receives `reviewed_report` which contains
`amended_report` (the final audit data). Map fields as follows:

```
reviewed_report.amended_report.url              → hero h1 <em> domain
reviewed_report.amended_report.audited_at       → topbar right + callout
reviewed_report.amended_report.overall_score    → exec stat card
reviewed_report.amended_report.mobile.scores.*  → mobile stat cards + chart
reviewed_report.amended_report.desktop.scores.* → desktop stat cards + chart
reviewed_report.amended_report.mobile.core_web_vitals → mobile CWV table
reviewed_report.amended_report.desktop.core_web_vitals → desktop CWV table
reviewed_report.amended_report.mobile.findings  → mobile score list
reviewed_report.amended_report.mobile.recommendations → mobile action cards
reviewed_report.amended_report.desktop.findings → desktop score list
reviewed_report.amended_report.desktop.recommendations → desktop action cards
reviewed_report.amended_report.critical_issues  → recs tab score list (red dots)
reviewed_report.amended_report.quick_wins       → recs tab action cards
reviewed_report.amended_report.summary         → "The Story" insight block
reviewed_report.reviewer_verdict               → recs tab verdict banner
reviewed_report.reviewer_notes                 → recs tab insight block
reviewed_report.flags                          → recs tab flags table
```

---

### HTML generation approach

Build the HTML as a Python string using an f-string template or a series of
helper functions. Do not use Jinja2 or any templating library — keep it pure
Python. The file must be fully self-contained: all CSS and JS inlined, no
external files except Google Fonts and Chart.js CDN links.

Escape any user-supplied strings (the URL, findings text, etc.) using
`html.escape()` before inserting into the template to prevent injection.

Output file naming:
```python
from urllib.parse import urlparse
from datetime import datetime

domain = urlparse(url).netloc.replace(".", "_")
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
filename = f"audit_{domain}_{timestamp}.html"
```

Save to `reports/` directory, creating it if it does not exist.
