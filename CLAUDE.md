# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file capital-budgeting / project-appraisal calculator
(`capital-budgeting-tool.html`), purpose-built for **real estate renovation
projects** specifically (not general corporate capital budgeting — see the
rate-calculator note in Architecture below for why that distinction shaped
the design). No build step, no dependencies, no backend — plain HTML/CSS/JS
designed to also be published as a Claude Artifact. Enter a project name, an
initial outlay, and a user-controlled number of annual net cash flows, plus a
discount rate (either typed directly or built up from real-estate deal
metrics), and it computes NPV, IRR, MIRR, payback, discounted payback, and
profitability index, then synthesizes a plain-language accept/marginal/reject
recommendation. All three charts are hand-built inline SVG (no charting
library), following the `dataviz` skill's mark/color/interaction rules.

## Running it

Open `capital-budgeting-tool.html` directly in a browser. There is no dev
server, package manager, linter, or test suite in this project.

Like its sibling `spanish-listening-practice/spanish-listening-practice.html`,
the file has no explicit `<!doctype>`/`<html>`/`<head>`/`<body>` wrapper —
the browser parses the leading `<meta>`/`<title>`/`<style>` tags into an
implicit `<head>` and everything after into an implicit `<body>`. This is
intentional (required by the Artifact publishing tool, which adds that
skeleton itself) — don't add explicit wrapper tags, it would break Artifact
republishing. `<meta charset="UTF-8">` is deliberately the literal first line
of the file: omitting it previously caused real accented-character/
typographic-punctuation corruption in `spanish-listening-practice.html` on
some browsers, so it's non-negotiable here too.

## Architecture

Everything lives in one `<script>` block:

1. **Financial engine** — pure functions over `cashFlows[0..N]` (index 0 is
   the signed initial outlay, stored exactly as typed — no forced sign-flip)
   and a decimal `rate`. Every function returns `null` (never `NaN`/throws)
   on an undefined case; the render layer prints "—".
   - `npv`, `npvDerivative` — textbook discounted-sum formulas.
   - `irr` — Newton-Raphson from a 10% guess first; on non-convergence
     (divergence, `maxIter` hit, or wandering to `r <= -1`) falls back to a
     coarse bracket-scan (`findNpvBracket`, `-99%` to `1000%`) plus bisection.
     Always computes `multipleSignChanges` via a sign-change count over
     `cashFlows` (Descartes' rule of signs) *independently* of solver
     success — a converged IRR on a series with more than one sign change
     still gets flagged as possibly non-unique, both in the stat tile (a `*`
     caveat) and in the recommendation reasons.
   - `mirr` — standard finance-rate/reinvestment-rate formula; only computed
     when `cashFlows[0] < 0` (a real outlay to normalize against).
   - `paybackPeriod` — generic cumulative-crossing walk with fractional-year
     interpolation; called twice in `compute()` (once on nominal
     `cashFlows`, once on `discountedSeries`) rather than duplicated, since
     discounting happens before the call, not inside it.
   - `profitabilityIndex`, `npvProfile`/`profileRange` (the latter sizes the
     NPV-profile chart's rate axis to comfortably include both the entered
     rate and the computed IRR, with headroom, capped at 500%).

2. **`recommend()`** — NPV sign is the primary, authoritative signal (base
   `accept`/`reject`/`marginal` from NPV alone, within a ~0.5%-of-outlay
   tolerance band). IRR and MIRR are only ever allowed to *demote* toward
   `marginal` or add a caveat reason — they never independently flip an
   NPV-driven accept/reject. This precedence is deliberate (NPV doesn't
   share IRR's reinvestment-rate or multiple-root pathologies) — don't
   "fix" a case where IRR looks strong but status stays `marginal`; that's
   the intended behavior, not a bug.

3. **State + two-container render split** — `state` is one mutable object
   (project name, discount/reinvestment rate + `discountTouched`/
   `reinvestTouched` flags so a deliberate manual override is never silently
   clobbered by a calculator, the `cashFlows` array, and the rate-calculator
   fields described in §5 below). Unlike `spanish-listening-practice.html`'s
   single `render()`, this file deliberately splits into **`renderForm()`**
   (the input fields, `#formCard`) and **`renderResults()`** (recommendation
   + stat tiles + charts, `#resultsHost`), each with its own container. This
   split exists because every keystroke needs to recalculate everything, but
   replacing the input elements themselves via `innerHTML` on every keystroke
   would steal focus mid-type. Text/number input `input` handlers call
   `renderResults()` only; structural changes (add/remove a cash-flow year,
   or flip a rate-calculator mode toggle) call `renderForm()` (rebuilding the
   affected markup) followed by `renderResults()`. `compute()` is the pure
   function in between — it reads `state` and returns every derived value
   both renderers need, called once per `renderResults()` invocation.

4. **Charts (`buildBarChart`, `buildCumulativeChart`, `buildProfileChart`)**
   — hand-built inline SVG per the `dataviz` skill: fixed 2-slot categorical
   color order (`--series-1` nominal, `--series-2` discounted — never
   swapped or repainted between charts), a legend whenever a chart has 2+
   series, single axis per chart (nominal vs. discounted always share one $
   axis; never a second y-axis), rounded-away-from-baseline/square-at-baseline
   bars (`roundedBarPath`), 2px lines with an 8px surface-ringed end marker
   (`endMarker`), and a shared hover/tooltip layer (`attachTooltips` /
   `showTooltip`) driven by `data-tip` JSON attributes on transparent hit
   targets — bars/years get a full-height hit rect (bigger than the marks
   themselves), the NPV-profile curve gets ~12 sampled hit points plus two
   dedicated markers for the entered rate and the IRR crossing. Every chart
   has a `<details>` "View as table" twin so no value is hover-only. Series
   colors are the exact, unmodified validated defaults from the `dataviz`
   skill's `references/palette.md` (categorical slots 1/2, the fixed status
   palette) — this environment has no Node.js available to re-run
   `scripts/validate_palette.js`, but no re-validation is actually needed
   since the hex values were not changed from the pre-validated reference
   instance, and this project's `--surface` values are close in lightness to
   the palette's reference surfaces (`#fcfcfb`/`#1a1a19`). If the surface
   tokens are ever changed materially, re-run the validator against the new
   surface before trusting the contrast numbers.

5. **Rate calculators (`buildDiscountCalcHtml`, `buildReinvestCalcHtml`,
   `equityYieldPct`, `bandOfInvestmentPct`, `reinvestmentCalcPct`)** — opt-in,
   collapsed-by-default `<details>` panels under the discount-rate and
   reinvestment-rate fields that let the user enter the *underlying deal
   metrics* instead of a bare percentage. Deliberately **not** corporate WACC
   (public-market debt/equity weights, CAPM beta) — this tool is for real
   estate renovation deals, so the discount rate instead uses the standard
   real-estate **Band of Investment (mortgage-equity) technique**: an
   LTV-weighted blend of a mortgage rate and a required equity yield rate
   (`state.discountMode`: `'leveraged'` blends both legs, `'allEquity'` uses
   the equity yield rate alone). The equity yield rate itself can be typed
   directly (`state.equityYieldMode === 'direct'`) or built up
   (`'build'`) from a risk-free rate plus three dropdown-suggested premiums
   (property type, market tier, renovation scope — `PROPERTY_TYPE_PREMIUMS`
   / `MARKET_TIER_PREMIUMS` / `RENOVATION_SCOPE_PREMIUMS`) and an illiquidity
   premium. **The dropdown values are illustrative rule-of-thumb starting
   points, not appraisals** — each pre-fills its adjacent numeric field but
   never locks it, and the panel says so; don't present them as more
   authoritative than that. The reinvestment-rate calculator reuses the
   *same* `state.riskFreeRatePct` (two separate `.risk-free-input` DOM
   elements, kept in sync on every edit — see `bindRateCalculators`) plus a
   reinvestment spread.
   - These calculators only ever **write into** `state.discountRatePct` /
     `state.reinvestRatePct` (via `syncDiscountFromCalculator` /
     `syncReinvestFromCalculator`, gated by the `*Touched` flags) — the
     NPV/IRR/MIRR engine in §1 always reads those two fields exactly as
     before and has no awareness the calculators exist.
   - Every calculator input is wired individually (`bindNumericCalcField`,
     `bindPremiumSelect`) rather than via a single delegated container
     listener, matching the rest of the file's convention — each handler
     updates one `state` key, patches the relevant computed-line
     `textContent` and the synced top-level field's `.value` **directly**,
     and calls `renderResults()` — never a full `renderForm()` — so no
     calculator keystroke ever steals focus from itself or a sibling field.
     Only the four mode-toggle buttons and the dropdowns' suggested-premium
     refill trigger visible markup changes; toggles call full `renderForm()`
     (safe — they're discrete clicks, not typing) while dropdowns just patch
     the one sibling input directly, matching the numeric-field pattern.
   - `state.discountCalcOpen` / `state.reinvestCalcOpen` track each panel's
     open/closed state explicitly (via a `toggle` listener) and feed the
     `open` attribute back in on every `renderForm()` — without this, a
     mode-toggle click while a panel is expanded would snap it shut, since
     `<details>` always renders collapsed by default.

## Design system

Token-based light/dark theming following the same convention as
`spanish-listening-practice.html`: base tokens on `:root`, a
`@media (prefers-color-scheme: dark)` override block, plus explicit
`:root[data-theme="dark"|"light"]` blocks so a manual theme toggle always
wins over OS preference. `--font-display` (serif) is reserved for the page
title only; everything data-related (stat tiles, chart text, tooltips,
labels) stays in the system sans per the `dataviz` skill's explicit "no
display/serif face on data" rule — the two conventions are deliberately kept
separate (branding vs. data legibility) rather than merged.
