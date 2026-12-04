# CoversEdge — Site Quality Audit (2026-12-01)

Audited the live site (covers-edge.vercel.app) + code against the site-quality checklist.
CoversEdge is a **personal single-file static tool**, so many "marketing site" items are N/A (pricing
tiers, testimonials, feature-card rows, lead forms, etc.). Marked those rather than inventing problems.

Status: findings only — nothing changed yet, waiting on Ben's go-ahead per item.

## Recommended first batch (highest value, low risk)
1. [ ] Accessibility names: add `aria-label` to the 4 bare `<select>`s (refresh, reference, edge-vs, view) and the 2 range sliders (`#vigk`, `#thresh`). Fixes 6 critical axe failures. (index.html)
2. [ ] Mobile: make the **Top Picks This Week** rows wrap/stack like the game cards — they clip off the right edge at 375px. (index.html renderTable top-picks block)
3. [ ] Dark mode contrast: "Use Demo Data" + "Grade results" buttons are light text on yellow (1.29:1); the API-key input stays light-on-light (1.2:1). Darken button text / fix input colors in `body.dark`.
4. [ ] Stale copy: empty-state heading still says "Enter Your API Key or Use Demo Data" and the key label/note are prominent even though the server key is active. Soften now that no key is needed.
5. [ ] Favicon + social preview: add a favicon/app icon and OG tags (title, description, image) so a texted/posted link isn't blank. (index.html <head>)

## Launch basics
- [x] HTTPS + HSTS — present (max-age 2yr, preload). FINE.
- [x] No secret keys in browser code — key is server-side in Vercel env via /api/odds. FINE.
- [x] Real 404 status on unknown paths (not a 200 masquerade). FINE.
- [x] Unique, specific page title. FINE.
- [ ] Branded 404 — currently Vercel's generic 404. Low priority for a personal tool.
- [ ] Favicon / app icon — MISSING.
- [ ] Open Graph image + meta description — MISSING (head has only charset/viewport/title).
- [ ] Analytics — none installed. Optional for a personal tool.
- [ ] sitemap.xml / robots.txt — none. Low priority (single private-ish tool).
- N/A: cookie banner (no non-essential cookies), form spam protection (no server-submitting form),
  "one clear main action" (tool, not a landing page).

## Accessibility (axe WCAG 2.1/2.2 AA)
- [ ] select-name (CRITICAL, 4): `#refresh-select` + the 3 control selects have no accessible name.
- [ ] label (CRITICAL, 2): `#vigk` and `#thresh` range inputs have no label.
- [ ] color-contrast: light mode 140 nodes, dark mode 11 nodes. Mostly small secondary text just under
  4.5:1 (soft brown `#7a6a5a` on cream ~4.25, orange `#d4380d` small text ~4.23). Worst: dark-mode yellow
  buttons 1.29, api input 1.2, tiny green edge pills (8px) 2.87.
- [ ] scrollable-region-focusable (SERIOUS): `.table-scroll` (desktop table) needs `tabindex="0"` for keyboard scroll.
- [ ] Tiny type: several labels at 6–8px (edge pills, time text) — below comfortable + fail contrast.
- [ ] `?` help / icon buttons: have aria-labels already (good). Verify focus outlines on all controls (unchecked).
- N/A so far: no positive tabindex found; images are logos with onerror fallback (decorative-ish).

## Looks AI-generated? (mostly PASSES — the design is distinctive/editorial)
- [x] No purple/blue gradients, no gradient text, no glass blobs, no feature-card row, no fake
  testimonials/stats/logo walls, no pill badges above headings, no fake terminal windows. FINE.
- [x] Button labels are specific + Title Case ("Fetch Lines", "Use Demo Data"), not "Learn more/Submit". FINE.
- [x] Real product demo (the board itself; "Use Demo Data"). FINE.
- [ ] Emoji used as icons/in headings: 🎯 Top Picks, 📊 My Record, ⚡ Pool Lines, 📌 Pool Grab, ↻/⬇ on
  buttons. Checklist says cut emoji-as-icons. Judgment call — they're playful but technically flagged.
- [ ] Em dash in the <title> ("CoversEdge — NCAAM Line Comparison"). Checklist flags em dashes in the
  social-preview title specifically. Swap for "·" or a colon.

## Fine design details / feel
- [ ] Tabular numbers: verify scores/lines/timers use tabular figures so digits don't jitter on refresh.
- [ ] 8px horizontal overflow at 375px (page scrolls sideways ~8px). Track down the culprit (likely the
  Top Picks row or a negative margin).
- [ ] Press-state / tap feedback on buttons and rows (scale 0.96, honor reduced-motion) — not present.
- Most section 4–6 motion patterns (count-up numbers, live flame, skeletons, origin-aware popups) are
  nice-to-haves for a personal tool; recommend only if Ben wants them.

## Done
- 2026-12-01 — Accessible names added to the 4 dropdowns + 2 sliders (cleared all critical axe failures).
- 2026-12-01 — Mobile Top Picks rows fixed (DK/sharp-true column hidden on phone; edge values no longer clip).
- 2026-12-01 — Dark-mode contrast fixed on "Use Demo Data"/"Grade results" buttons + the API-key input.
- 2026-12-01 — Stale empty-state copy reworded for the active server key; title em dash → middle dot.
- 2026-12-01 — Favicon + meta description + OG/Twitter tags added; generated og.jpg (1200×630) preview image.
- 2026-12-01 — Filter/sort bar no longer causes sideways page scroll on phones (verified pageOverflow = 0 at 375px).
- 2026-12-01 — Typeface swap: Syne → Space Grotesk (display) and IBM Plex Mono → Space Mono (numbers), for a sharper data-tool feel. Wordmark now fluidly scales via clamp(1.45rem, 7.2vw, 2.6rem) + nowrap so COVERSEDGE never clips on phones (verified pageOverflow = 0 at 375px).
- 2026-12-01 — Numbers font: Space Mono → Spline Sans Mono. Spline has a 300/400 weight (Space Mono was 400-only), so the fine print (timestamps, juice, meta) reads lighter and the dense line table is calmer and more readable. Display stays Space Grotesk.
- 2026-12-03 — Prominent lean flags. Folded juice-lean + steaming into one strength tier (Lean / Strong lean / Hot lean) via leanStrength(). Each flagged game now gets a graded left-edge strip (scan the slate before tip) + an inline strength badge with intensity bars. Desktop table + mobile cards (mobile had NO lean flags before). "No play" rows still suppress the lean. Verified tiers 1-2 render, pageOverflow=0 at 375px, row height unchanged.
- 2026-12-03 — Graded lean badge added to Top Picks too, replacing the old small ⚡/📈 icons. All three surfaces (table, mobile cards, Top Picks) now use the same Lean/Strong/Hot badge.
- 2026-12-03 — Fixed the "X PT EDGE" (.var-mid) badge contrast in dark mode: it used color:var(--ink), which flips light in dark → light-on-yellow. Now fixed dark text (#1a1205), matching the Grade/Demo buttons. Audited all yellow/gold surfaces — this was the only offender.
- 2026-12-04 — Key for the edge badge + lean meter. Legend and the ? help popover each got two new rows that render the REAL badges inline: Edge size (⚠ EDGE / EDGE / MIN) and the unified Lean meter (⚡/🔥 with intensity bars). Removed the stale separate ⚡/📈 rows (the board folds both into the one lean meter now). Edge badge also gained a hover tooltip (matching the lean badge). Added white-space:nowrap to .var-badge so ⚠ labels never wrap. Verified both themes + popover.
- 2026-12-04 — Checked the other edge badges for the var-mid contrast bug — none had it (var-high white-on-accent and var-low --soft text don't theme-flip). Only cosmetic follow-up: gave the var-low "minimal" pill a faint light fill in dark mode (body.dark .var-low bg rgba(255,255,255,0.08)) so it reads as a pill instead of floating text. Light mode unchanged.
- 2026-12-04 — Floating quick-reference key. On a 100+ game slate the legend was stranded at the very bottom, below the whole board, with no sticky header to reach it. Replaced the bottom legend bar with a fixed ⚿ Key button (bottom-left, inverts per theme, clears the bottom-right toasts) that pops the full legend as a compact scrollable card (max 72vh) at any scroll depth. Closes via ✕ / button / backdrop / Esc. Legend now lives in one place (removed the old .legend block). Mobile identical. Verified dark+desktop, light+mobile, open/close, Esc.
