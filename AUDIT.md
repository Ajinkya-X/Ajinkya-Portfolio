# Portfolio Audit — Ajinkya-Portfolio

Read-only audit, 23 Aug 2026. No site files changed. Visual identity and the ocean/depth concept are treated as fixed; nothing below proposes replacing them.

Audited: `index.html` (947 lines), `styles.css` (1293), `script.js` (468), `assets/`, `images/`, git history.

---

## 1. Current architecture

A hand-written static site with no build step, no framework, no package manager. Three files plus two asset folders, 992K on disk of which the resume PDF is 234K and an unused photo is 69K — the actual page is 128K of text.

```
index.html    42K   947 lines
styles.css    63K  1293 lines
script.js     22K   468 lines
assets/       Ajinkaya_Pratap_Bhosale_Resume.pdf (234K)
images/       Ajinkya.jpeg (69K, never referenced by anything)
README.md     50 bytes
.gitattributes
```

**CSS** uses a three-layer token system: primitives (`--abyss-950` … `--abyss-500`, `--biolume-400`, `--sonar-300`, `--nautilus-300`), semantics (`--bg`, `--text`, `--border`, `--primary`), then component-level values. A `[data-theme="light"]` block at lines 95–117 overrides the semantic layer only, which is the right shape.

The organising idea is a scroll-driven descent. JS writes a `--depth` custom property (0→1) onto `:root` on every scroll frame, and a `data-zone` attribute onto `<html>` with one of `sunlight / twilight / midnight / abyss / hadal`. Everything zone-aware — the depth gauge, the fish, the jellyfish, the whale, the anglerfish — keys off that single attribute, so the wildlife and the readout can never disagree. That is a genuinely good piece of architecture.

Ambient layer is one page-wide `position:fixed` `.water` element containing a three.js `Points` marine-snow field, a sky band that fades with depth, 13 rising bubbles, and a five-species creature system built from SVG `<symbol>` + `<use>`.

Breakpoint ladder: `hover:none`, 1280 (min-width), 1100, 900, 700, 620, 520, 400, plus a short-landscape and a safe-area block. `--gutter` steps down 2.8 → 2.6 → 2.5 → 2.4 → 2.2 → 1.9rem. Three separate `prefers-reduced-motion` blocks.

**JS** is a single 468-line IIFE with `"use strict"`, `$`/`$$` helpers, and two feature flags (`reduce` for reduced-motion, `isTouch`). One rAF-throttled scroll handler drives depth, zone, progress bar, scroll-spy and nav auto-hide. Two independent rAF loops run the skill sphere and the marine snow; both pause on `visibilitychange`.

**External dependencies:** Google Fonts (Sora, Space Grotesk, Unbounded) and three.js r128 from cdnjs. Both render-blocking; three.js is ~600K over the wire and loads before `script.js`.

**Git:** `main`, remote `github.com/Ajinkya-X/Ajinkya-Portfolio`. Working tree clean. **Three commits are unpushed** — `24e6b76`, `6b06d50`, `ef56414`. GitHub Pages is not yet enabled.

---

## 2. What is already good

Don't touch these.

**The dark theme's contrast is fully compliant.** I computed WCAG relative luminance for every text token against `--bg`: foam 8.14:1, mist 5.42:1, mist-dim 4.50:1, danger 4.84:1, biolume-400 5.74:1, nautilus-300 4.90:1, sonar-300 4.87:1. Everything clears AA, several clear AAA.

**Focus is visible globally.** A single `:focus-visible{outline:2px solid var(--primary);outline-offset:3px}` covers the whole site. Most portfolios have nothing.

**Reduced-motion is handled seriously** — not one token gesture but three blocks plus a `reduce` flag in JS that skips the typing animation, the smooth scroll and the cursor.

**Performance instincts are right in several places.** The scroll handler is rAF-throttled with `{passive:true}`. Both animation loops stop when the tab is hidden. Under 700px the blurred full-viewport caustic layer and the reveal blur are dropped — that is exactly the right call for phone GPUs. The depth rail is gated to ≥1280px based on actual layout math rather than a guess.

**three.js absence is guarded** (`typeof THREE === "undefined"`), so a CDN failure degrades instead of throwing.

**The form has real `<label for>` pairs.** All external links carry `rel="noopener"`. One `<h1>`. `lang="en"` set. `overscroll-behavior:contain` on the mobile menu. `scroll-padding-top:104px` so anchors don't land under the fixed header. `touch-action:pan-y` on the skill sphere so it doesn't eat vertical scroll.

**The header alignment trick is elegant:** `padding-inline:calc(var(--gutter)/2)` on the nav plus `width:min(100%,var(--maxw))` on the shell makes the floating pill resolve to exactly `100% - gutter`, identical to `.wrap`. Header edges stay flush with section edges at every width.

**The CSS is commented with reasons, not restatements.** Several comments record why a rule exists (why `backdrop-filter` is dropped on mobile, why the card icon's 3D pop is disabled on touch). That is rare and worth preserving.

---

## 3. Bugs and problems

### Critical

**3.1 — A single JS failure blanks the page.** `.reveal{opacity:0}` is the initial state for most content, and the preloader is removed by JS. There is no `<noscript>`, no `<main>` landmark, no skip link. If `script.js` 404s, throws, or is blocked, the visitor gets a covered or empty screen. For a portfolio being opened by recruiters on unknown networks this is the highest-severity item in the file.

**3.2 — The contact form silently destroys messages.** It builds a `mailto:` URL, sets `window.location.href`, shows a toast reading "Opening your email app…", then calls `form.reset()` unconditionally. If no mail client is registered — common on desktop Chrome, on borrowed machines, in corporate environments — nothing opens, nothing sends, and the typed message is wiped. The user believes they contacted you. This is worse than having no form.

**3.3 — The light theme was never contrast-checked and fails badly.** Measured against the light `--bg`:

| Token | Value | Ratio | Used for |
|---|---|---|---|
| `--primary` | `#0BA396` | **2.87:1** | links, hovers, **the focus ring** |
| `--biolume-500` | `#12C4B6` | **2.00:1** | accents |
| `--secondary` | `#4C7DF0` | **3.49:1** | `.eyebrow`, `.card-links a`, `.copy-btn` |
| `--tertiary` | `#8A66F5` | **3.62:1** | `.tl-item .yr` |
| `--text-dim` | `#6F8CA0` | **3.23:1** | `.f-cap`, `.side-cap`, `.f-base` |

All five fail AA for small text (4.5:1). `--primary` at 2.87:1 also fails WCAG 1.4.11's 3:1 minimum for non-text UI, which means **the focus indicator itself is not visible enough in light mode** — the one thing keyboard users depend on.

**3.4 — The modal lies about being a modal.** It carries `aria-modal="true"` but has no focus management at all: focus is never moved in, Tab is not trapped, focus is never restored on close, and the background stays fully tabbable. A screen-reader or keyboard user opens a project and immediately tabs into invisible content behind the overlay.

**3.5 — Layout thrashing on every scroll frame.** Inside `onScroll()`, `moveIndicator()` reads `offsetWidth`/`offsetLeft` and then writes `style.width`/`style.transform`; separately `sections.forEach(s => s.offsetTop)` forces more reads. Read-then-write in the same frame forces synchronous reflow every frame. This is the main cause of scroll jank, and it is on the same frame budget as the two rAF loops.

### High

**3.6 — Scroll-spy never highlights Home.** `sections = $$("section[id]")` but `#hero` is a `<header>`, so it is never in the list and the nav never marks it active.

**3.7 — `#certs` exists but has no nav link.** The section is reachable only by scrolling past it.

**3.8 — "Code · soon" links are not links.** Three `<a class="soon">` elements (index.html 522, 568, 611) have no `href`. Without one an anchor is not focusable and not announced as a link — keyboard users cannot reach them, and they look interactive to everyone else.

**3.9 — The mobile menu traps keyboard users.** No Escape handler, no focus trap, no focus restore. `document.body.style.overflow="hidden"` is also unreliable on iOS Safari, so the page behind can still rubber-band.

**3.10 — Heading order skips a level** in five places: h2 → h4 with no h3 (index.html 404/408/413, 438/447/456/466, 660, 867/875). Screen-reader users navigating by heading lose the structure.

**3.11 — `if (!isTouch || true)` is a dead condition** — the `|| true` makes the guard meaningless, so touch devices run a code path that was meant to be excluded.

**3.12 — `prefers-color-scheme` is never consulted.** The site always boots dark and ignores the visitor's OS setting.

### Medium

**3.13 — Nav auto-hide can hide a focused element.** Tabbing while the nav slides up leaves focus on an off-screen control.

**3.14 — Both rAF loops run forever, off-screen included.** The skill sphere writes 3 style properties across 15 spans every frame (45 writes/frame) whether or not it is in the viewport; marine snow uploads a full `BufferAttribute` of 190 particles every frame. Neither is intersection-gated. On a mid-range phone this is continuous battery drain while the visitor reads text far from either element.

**3.15 — The role-typing `setTimeout` recursion never terminates.** It keeps scheduling itself for the life of the page even when the hero is scrolled far off-screen.

**3.16 — `#drMark` remains in the HTML** though nothing in JS references it any more.

**3.17 — `data-theme="dark"` is hardcoded in the HTML** while `setTheme("dark")` *removes* the attribute. The two disagree about what "dark" means; it works today only because dark is also the default.

---

## 4. Unfinished features

**Every project says "Code · soon". This is the single biggest credibility problem on the site.** Three projects, zero viewable code, zero live demos. A recruiter's first instinct on a developer portfolio is to click through to the repo. Right now all three paths dead-end, which reads as "nothing shipped" regardless of how good the writing is.

The contact form has no backend — see 3.2. The CCNA certification has no verification link. `images/Ajinkya.jpeg` is in the repo but referenced nowhere. `README.md` is 50 bytes, and it is the first thing anyone sees on the GitHub repo itself.

Missing entirely: favicon, `robots.txt`, `sitemap.xml`, canonical URL, Open Graph tags, Twitter card, JSON-LD `Person` schema, `theme-color`, `.gitignore`, `LICENSE`, `404.html`. GitHub Pages is not enabled, so the site has no public URL yet.

---

## 5. Content improvements

**The counters undercut you.** `data-count="2026"` animates 0 → 2026, which is a graduation year being displayed as an achievement metric — it reads as noise. `data-count="1"` under "Certification" is arithmetically true and rhetorically damaging; a single certification stated as a headline number invites the comparison you don't want. Better: replace both with things that grow — languages, or total commits, or projects shipped — or drop the counter treatment and state the year and the cert as plain facts in prose.

**The Java filter matches one project.** The filters are Java / Web app / AI, but only one card is actually Java; the other two are Python/Flask/OCR, and their visible tags say so. A visitor who clicks "Java" on a site headlined "Full Stack Java Developer" sees a single result. That is the positioning gap, and no amount of copy fixes it — it needs either a second Java project or a reframing of how the three are presented.

**Instagram sits beside GitHub and LinkedIn in the hero.** On a page whose whole job is to read as professional, it is the one link that isn't.

**`<span class="logo-caret">_</span>` is a leftover** from the retired mono/IDE direction. It is incoherent with Unbounded and screen readers announce it as "underscore" inside your name.

The prose itself is good — specific, not inflated, no fabricated metrics. Leave it.

---

## 6. UI/UX improvements

The strongest available upgrade is **giving the depth metaphor an exit**. The dive currently ends in a compact footer band; there is no moment where the visitor is told what to do at the bottom other than two buttons. The zone system is a narrative and narratives want a resolution — a single clear "you've reached the floor, here's how to reach me" beat, still inside the existing visual language, would land.

Second: **project cards need proof, not polish.** Whatever design work happens, a card with a working repo link outperforms a card with better hover physics.

Third: **the modal is the deepest interaction on the site and the least finished.** Fixing focus management (3.4) is an accessibility fix, but it is also a UX one — Escape-to-close and a trapped Tab cycle are what make an overlay feel solid rather than like a div that appeared.

Fourth: the form gives no inline validation and no per-field error state. Errors surface as a toast, which is the wrong channel for "this field is wrong".

Fifth: nothing tells the visitor a theme toggle exists until they find the icon, and the toggle's own state isn't announced.

---

## 7. Mobile problems

The responsive work is above average — the ladder is real, `--gutter` steps down properly, grids collapse, the caustic layer is dropped, the sphere shrinks 330 → 300 → 270 → 250px, and the stat grid goes 4 → 2 → 1 column. Specific remaining issues:

**Tap targets are consistently 38–40px**, under the 44px minimum: the nav-tools buttons and the burger (styles.css 330, 346) at 40px, `.modal-close` at 38px, `.socials a` at 40px under 520px, `.contact-side .row .ic` at 40px. Individually minor, collectively a lot of missed taps.

**`body{overflow:hidden}` for the menu doesn't hold on iOS Safari** (3.9). The fix is position-fixing the body with a preserved scroll offset, or `inert` on the background.

**No Escape and no focus trap in the fullscreen menu** — this matters on tablets with keyboards.

**Both rAF loops keep running** (3.14), which on mobile is a battery and thermal issue, not just a frame-rate one.

**Text sizes reach 0.6–0.66rem** (roughly 10px) in the depth-sounder labels and footer caps at the smallest breakpoints. Legible on a good display in good light, marginal otherwise.

**three.js is unconditionally loaded on phones** — ~600K of render-blocking script for a 190-particle field, on the connection most likely to be slow.

---

## 8. Technical and code-quality problems

**The z-index stack is unmanaged.** Actual values in use: `-1, 0, 1, 2, 3, 800, 1000, 1002, 2000, 9995, 9998, 9999`. Preloader 9999, cursor 9998, toasts 9995, modal 2000, progress bar 1002, nav 1000, socials 800. No scale, no tokens, and a 795-step gap between two adjacent layers. This works today and will break the first time something new needs to sit between two of them.

**three.js has no `defer` and no `integrity` hash.** Both are one-attribute fixes; the missing SRI means a compromised CDN can execute arbitrary script on your site.

**`innerHTML` is used** for the modal's highlight/tag rendering and for toasts. The data is internal so this is not currently an XSS vector, but it is the pattern that becomes one the moment any of that content comes from outside.

**Inline `style=` attributes** remain on the submit button and the contact-side résumé button, bypassing the token system.

**`README.md` at 50 bytes** is a code-quality problem as much as a content one — the repo is part of the portfolio.

Positives worth noting: `"use strict"`, no globals leaked, consistent helper use, no dead CSS found in an orphan-selector sweep, no undefined `var(--x)` references, no undefined `@keyframes` in either direction, and every `<use href="#x">` resolves to a real `<symbol>`.

---

## 9. SEO and accessibility problems

**SEO.** The head has `charset`, `viewport`, `title` and a `meta description` — and nothing else. No canonical, no Open Graph, no Twitter card, no favicon, no `theme-color`, no `robots.txt`, no `sitemap.xml`, no JSON-LD. Practical consequence: **when you paste your portfolio link into LinkedIn, a DM, or an email, it renders as a bare URL with no title card, no description and no image.** For a job-seeking site shared primarily by link, that is the highest-leverage SEO gap. There is also no `<main>` landmark and no heading-level continuity (3.10), both of which crawlers use for structure. And the site isn't published yet, so none of it is indexable at all.

**Accessibility, beyond the contrast and focus items in section 3.** There is not a single `aria-live`, `role="status"`, `aria-describedby`, `aria-invalid` or `aria-required` anywhere in the file. Concretely: form validation errors, every toast, and the "copied!" confirmation are all completely silent to screen readers — a blind visitor submits the form and receives no feedback whatsoever. `#toast-wrap` is a bare `<div>` where it should be a live region.

`.form-field input:focus{outline:none}` replaces the global focus ring with a border and box-shadow. That is a legitimate design choice, but combined with the light theme's 2.87:1 `--primary` it means focus is hard to see in light mode in exactly the component where it matters most.

No skip link, so keyboard users traverse the entire nav on every page load.

---

## 10. Prioritized implementation plan

### Critical — do before sharing the link with anyone

1. **Make the page survive JS failure.** Add `<noscript>`, wrap content in `<main>`, add a skip link, and make `.reveal` degrade to visible without JS (3.1).
2. **Fix or remove the contact form.** Either wire a real endpoint (Formspree/Web3Forms are free and need no backend) or drop the form and lead with the email button. Do not ship a form that eats messages (3.2).
3. **Fix light-theme contrast.** Darken `--primary`, `--secondary`, `--tertiary`, `--biolume-500`, `--text-dim` in the light block until each clears 4.5:1, and `--primary` clears 3:1 as a focus ring. Semantic-layer-only change; the dark theme and the ocean palette are untouched (3.3).
4. **Publish it.** Enable GitHub Pages (Settings → Pages → main / root) and `git push origin main` — three commits are sitting unpushed. The site currently has no public URL.

### High — do before applying to anything

5. **Ship the project links.** Push the three repos and replace "Code · soon" with real hrefs. Nothing else on this list moves the needle as much (4).
6. **Add the link-preview metadata:** Open Graph, Twitter card, canonical, favicon, `theme-color`. This is what makes the link look real when you paste it (9).
7. **Fix modal focus management** — move focus in, trap Tab, restore on close, Escape to close, background `inert` (3.4).
8. **Fix mobile menu keyboard behaviour** — Escape, focus trap, and an iOS-safe scroll lock (3.9, 7).
9. **Add live regions** — `role="status"` on the toast wrapper, `aria-live` for form feedback, `aria-invalid`/`aria-describedby` on fields (9).
10. **Give the anchor-less "soon" links an `href` or make them `<span>`s** — right now they are neither (3.8).
11. **Fix the counters.** Drop or replace `2026` and `1` (5).
12. **Rewrite `README.md`.** The repo is part of the portfolio (4).

### Medium

13. Fix scroll-spy so Home highlights (3.6); add a `#certs` nav link (3.7).
14. Split `moveIndicator()` into a read phase and a write phase to stop per-frame reflow (3.5).
15. Gate both rAF loops behind `IntersectionObserver`; stop the typing recursion when the hero leaves the viewport (3.14, 3.15).
16. Add `defer` and an `integrity` hash to three.js; consider loading it only above a width/connection threshold (7, 8).
17. Repair heading order — h2 → h3 → h4 (3.10).
18. Honour `prefers-color-scheme` on first load (3.12).
19. Raise every interactive target to 44px (7).
20. Introduce z-index tokens on a documented scale (8).
21. Remove the dead `|| true`, the `#drMark` id, and reconcile the `data-theme` mismatch (3.11, 3.16, 3.17).
22. Add inline form validation with per-field error states (6).
23. Add a verification link to the CCNA entry (4).

### Low

24. Remove `.logo-caret` — a leftover from the retired IDE direction (5).
25. Move Instagram out of the hero socials, or into the footer (5).
26. Decide on `images/Ajinkya.jpeg`: use it or delete it (4).
27. Replace the two inline `style=` attributes with classes (8).
28. Swap `innerHTML` for `textContent` + `createElement` in the modal and toast paths (8).
29. Add `robots.txt`, `sitemap.xml`, JSON-LD `Person`, `.gitignore`, `LICENSE`, `404.html` (4, 9).
30. Give the dive an ending beat at the seafloor — a single clear call to action inside the existing visual language (6).
31. Confirm the name spelling. The site uses "Ajinkaya" throughout, matching the résumé, email and LinkedIn; you write "Ajinkya" in chat and the repo is `Ajinkya-Portfolio`. Pick one and make it consistent everywhere.

---

## One caveat about this audit

Everything above comes from reading the source, not from viewing the page. There is no browser in my environment. Static analysis of this codebase has already missed at least one serious visual bug that you spotted instantly by looking — a header rule that was valid CSS applied to the wrong element. Assume that anything in the "what is good" section is *structurally* sound rather than *visually* verified, and treat your own eyes as the authority on how it actually renders.
