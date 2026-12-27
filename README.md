# FocusTrail: Accessibility UI Tracker

FocusTrail is a single-page tool that **tracks how people really use a page with a keyboard** and **audits it for accessibility barriers** at the same time. It shows the page's tab order on screen, records the path your focus takes, flags missing focus indicators, scores the page against WCAG, and lets you change display settings to see how the interface copes.

It needs no install, no server and no CDN scripts. Everything runs locally in your browser.

## Why it is different

Most accessibility checkers only read the code. FocusTrail also **watches the user**: it records keyboard and mouse use, the order focus moves, backward focus jumps, missing focus rings and form errors that screen readers are never told about. You can then switch the problems off and watch the score and the behaviour improve.

## Features

| Area | What it does |
|---|---|
| **Page under test** | A sample sign-up form that can show **common accessibility problems** or the **fixed version**, so you can compare before and after |
| **Tab order overlay** | Numbered badges show the real order of Tab stops. Red badges mark positive `tabindex` values that scramble the order |
| **Audit with score** | A built-in rule engine gives a score out of 100, lists every error and warning with its WCAG reference, and highlights the element when you press **Show on page** |
| **Score history** | A small chart shows how the score changes between runs |
| **Live tracker** | Keyboard vs mouse use, Tab presses, focus stops, backward focus jumps, missing focus rings, form errors, unannounced errors and time on task |
| **Focus trail and event log** | The order you visited elements, with warnings, plus a timestamped log |
| **Contrast checker** | Pick two colours and get the WCAG ratio with AA, AAA, large text and UI component results |
| **Display preferences** | Themes (system, light, dark, sepia, high contrast), text size, line spacing, readable font, reduced motion, and colour-vision simulation |
| **Report** | Download everything as JSON or copy a one-line summary |

## Audit rules

| Rule | WCAG |
|---|---|
| Images need alt text | 1.1.1 |
| Form fields need a real label, not just a placeholder | 3.3.2 |
| Buttons and links need an accessible name | 4.1.2 |
| Link text must describe its purpose | 2.4.4 |
| Clickable elements must work with a keyboard | 2.1.1 |
| Avoid positive `tabindex` | 2.4.3 |
| Group radio buttons with a legend | 1.3.1 |
| Heading levels must not skip | 1.3.1 |
| Touch and click targets at least 24 by 24 px | 2.5.8 |
| Text contrast of 4.5:1 (3:1 for large text) | 1.4.3 |
| Personal-data fields should have `autocomplete` | 1.3.5 |

Score = 100 minus 10 per error and 4 per warning (minimum 0).

## How to run

1. Download `index.html`.
2. Open it in any modern browser.
3. Click into the page under test and navigate with **Tab**, **Shift+Tab**, **Enter** and **Space**.
4. Open the **Live tracker** tab to see what was recorded, and the **Audit** tab for the score.
5. Untick **Show common accessibility problems**, repeat, and compare.

To publish it, enable GitHub Pages for the repository (Settings, then Pages).

## How tracking works

- `keydown` and `pointerdown` events are counted to split keyboard and mouse use.
- `focusin` events build the focus trail. A **backward jump** is when Tab moves focus to an element earlier in the document.
- After each keyboard focus, the computed style is checked for an outline or shadow. If none exists, a **missing focus ring** is logged.
- On form errors, the tool checks whether the message is in a live region (`role="alert"`). If not, it is counted as an **unannounced error**.
- The audit engine reads the DOM and computed styles. Contrast uses the WCAG relative-luminance formula, including translucent backgrounds, and the displayed ratio is floored so 4.499 never shows as 4.5.

## Built with

HTML, CSS and vanilla JavaScript. SVG filters for colour-vision simulation. `localStorage` for saved preferences. No libraries.

## Accessibility of the tool itself

Skip link, landmarks, an accessible tab widget with arrow-key support, visible focus rings, live regions for results, text labels on all severity badges (not colour alone), four themes including high contrast, and respect for `prefers-reduced-motion` and `prefers-color-scheme`.

## Limitations

- Automated checks cover only part of WCAG. They do not replace testing with a screen reader and real users.
- The audit inspects the built-in sample page, not arbitrary websites. Browsers block scripts from reading other sites, so auditing any site would need a browser extension.
- Colour-vision simulation is an approximation using standard colour matrices.
- The focus ring check is a heuristic based on outline and shadow only.

## Ideas for future work

- Package the engine as a browser extension to audit any site
- Record and replay a full keyboard session
- Add checks for ARIA roles, landmarks and live-region misuse
- Compare two sessions side by side

## Author

Your name here
