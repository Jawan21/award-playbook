# Toolkit: what award-level sites are built with, and how to use it on our sites

Researched 22 December 2026. Each tool has its licence/cost, what it is for, and whether it fits the owner's usual setup (plain HTML/CSS/JS on Cloudflare Pages, no build step, self-hosted, light on mobile). Items marked **(check)** came from secondary sources or conflicting sources: verify on the vendor's own page before promising anything to a client.

## 0. The honest picture (read this first)

- **The two 2025 Awwwards Sites of the Year:** Lando Norris (by OFF+BRAND) was built on **Webflow with GSAP, WebGL (Three.js) and Rive** for motion. Messenger (by abeto) is a **Three.js** WebGL mini-planet, and also won Developer Site of the Year.
- **What judges score:** Design 40%, Usability 30%, Creativity 20%, Content 10%. Honorable Mention needs about 6.5+, Site of the Day about 7.5+. Template-looking and AI-generated layouts are recognised quickly and score badly. One third-party analysis found **usability was every winner's lowest score**, and first loads ranged from about 1.4 MB to 20.9 MB. So: a calm, fast, usable site with **one unforgettable moment** beats a heavy show-off site.
- **Four of twelve measured winners used no WebGL at all.** WebGL is optional.
- **The winning formula in practice:** a strong visual identity, real photography, scroll that tells a story, GSAP + Lenis (or native CSS) for motion, and a performance budget that holds 60 fps on mid-range phones.
- **Stretch targets some studios use** (tighter than Google's "good"): LCP under 1.5 s, CLS under 0.05, INP under 100 ms. No jury publishes a page-weight cap; ignore blog claims of a fixed MB limit.

## 1. Core kit (free, vanilla JS, fits our static sites)

| Tool | What it does | Licence / cost | Fit and notes |
|---|---|---|---|
| **GSAP** (+ ScrollTrigger, SplitText, Flip, MorphSVG, DrawSVG, MotionPath, Draggable, CustomEase, Inertia) | The industry-standard animation engine: timelines, scroll-pinning, text splitting, morphing | **Free including all former paid plugins, commercial use allowed** since Webflow's change (licence effective 30 Apr 2025). One restriction: you may not use it to build a visual animation builder that competes with Webflow | Core is about 23 KB. Self-host the files, load only on pages that need it, pin an exact version. Latest seen: 3.15.x. Best for: pinned scroll stories, kinetic headlines, page choreography |
| **Lenis** | Smooth scrolling on top of the browser's own scroll (keeps sticky, anchors, accessibility working) | MIT, free, about 2 KB | Pairs with GSAP ScrollTrigger (`lenis.on('scroll', ScrollTrigger.update)` and drive `lenis.raf` from the GSAP ticker). Known limits: no support for CSS scroll-snap, capped at 60 fps in Safari, pauses over iframes (our Google Maps embed). Disable under reduced motion. Locomotive Scroll v5 is now just a wrapper around Lenis |
| **Native CSS scroll-driven animations** | `animation-timeline: scroll()` / `view()`: scroll effects with no JavaScript, run off the main thread | Free, built into browsers | **Baseline since 27 Oct 2026** (Firefox 159 was the last engine; Chrome/Edge 115, Safari 26). This should replace many hand-written scroll listeners. Keep a plain fallback for older browsers |
| **View Transitions** | Native page-to-page morphing (`@view-transition { navigation: auto; }`) | Free, built in | Same-document transitions are broadly supported; cross-document is still strongest in Chromium **(check)**. Use as progressive enhancement. Barba.js (about 7 KB) is the older approach for multi-page sites |
| **Plain CSS power features** | `clamp()` fluid type, container queries, `:has()`, `@property`, OKLCH colour, `clip-path` reveals, `mix-blend-mode`, `backdrop-filter` | Free | Baseline in current browsers. `clip-path` reveals are the signature image technique and are GPU-friendly |
| **Speculation Rules** | Instant page loads by prerendering likely next pages | Free, built in (Chromium) | One `<script type="speculationrules">` block. Cheap win for multi-page sites |

## 2. 3D and shaders (use sparingly; one hero moment, never the whole site)

| Tool | What it is | Licence / cost | Fit and notes |
|---|---|---|---|
| **Three.js** | The standard for web 3D | MIT, free. Latest seen: r186 (Sept 2026), r187 referenced since; main focus is now the **WebGPURenderer** with TSL shading language (WebGL fallback available) | About 150 KB. Self-host, pin the version, lazy-load only when the section nears the viewport. Always provide a static poster for phones, low-power mode and reduced motion |
| **OGL** | Tiny WebGL library (about 29 KB total) | MIT | Best choice for a single shader hero or image-distortion effect when full Three.js is overkill |
| **Curtains.js** | Image-on-plane distortion | Free **(check maintenance status)** | Simple hover-distortion galleries |
| **Theatre.js** | Visual keyframe editor for cinematic 3D scenes | Open source **(check)** | Only if a project is a true 3D experience |
| **React Three Fiber (+ Drei)** | Three.js for React | MIT | Only for React projects. Not our default |

## 3. Design-side tools (visual, no or low code)

| Tool | Use it for | Cost and licence notes |
|---|---|---|
| **Rive** | Interactive vector animation with state machines (the Lando Norris site's motion). Small files, runs on web and mobile | Free plan (about 3 files); paid from about $9 to $24 per month depending on tier. **Prices vary between listing sites (check)** |
| **Spline** | Designing interactive 3D in the browser and embedding it | Free plan with watermarked web exports; paid roughly $12 to $20 per month **(check)**. Runtime is heavy: use as a poster-first, lazy-loaded embed |
| **Unicorn Studio** | No-code WebGL shader scenes (90+ effects) you design on a layer canvas and embed (runtime about 29 KB gzipped) | **Free plan has the Unicorn logo and a limit of 8 to 10 published scenes (sources differ). One source says the free plan excludes commercial use, so client work needs the paid Legend plan (check)**. Embeds load from their service unless you use the paid code export for self-hosting, which conflicts with our "self-host everything" rule |
| **LottieFiles / Lottie Creator** | Simple play-once animations | Free tier; lighter than Rive but less interactive |
| **Figma Motion / Figma** | Design and motion prototyping | Figma launched Figma Motion in 2026 **(check)** |
| **Webflow / Framer** | When a client needs a CMS they will edit themselves. Webflow built the 2025 Site of the Year | Paid hosting plans. Our default stays hand-coded static; choose these only when the client needs self-service editing |

## 4. Quality and delivery tools

| Tool | Use |
|---|---|
| **Playwright** (headless Chromium) | Our test rig: click everything, screenshot, check overflow and console errors. See `AWARD-PLAYBOOK.md` |
| **Lighthouse / PageSpeed Insights, WebPageTest** | Performance, Core Web Vitals, accessibility scores. Run on mid-range mobile settings (not only desktop) |
| **axe DevTools / browser a11y checks** | Contrast, keyboard, ARIA. Judges and the EU Accessibility Act (in force since mid-2025) both care |
| **fonttools `pyftsubset`** | Cut self-hosted fonts to the needed characters (our 51 KB to 18 KB win). Fontsource packages on npm are a good font source |
| **AVIF / WebP** | Image formats: AVIF about half the size of JPEG. JPEG XL now works in Chrome 155 and Firefox 158 and Safari 17 but **not Edge**, so do not rely on it yet |
| **Squoosh or `sharp`** | Image compression workflow |
| **Howler.js** | Sound, if a project truly needs it. Always opt-in (browsers block autoplay), tiny UI sounds under 0.3 s, ambient at very low volume |

## 5. Rules for using these tools on our sites

1. **Self-host and pin.** No third-party CDN scripts on client sites (privacy and speed). Download the file, put it in `assets/`, pin an exact version, keep the licence beside it.
2. **Load late.** Import heavy libraries only when their section nears the viewport (`IntersectionObserver` plus dynamic `import()`).
3. **Prefer native first.** If CSS scroll-driven animations, View Transitions or `clip-path` can do it, do not ship a library.
4. **Gate by capability:** fine pointer, wide screen, no reduced motion, and a lite path for phones. Never hover-only.
5. **Licence check before every paid or free-tier tool** (see Unicorn Studio). Write the result in the site's file in `sites/`.
6. **Update the privacy page** whenever a tool stores data or loads a third-party service.

## 6. What makes a "$10k site" (for pitching and for scoping)

Market data (US hotels, 2026): a hotel website costs about **$4,350 to $17,400 from a freelancer and $10,150 to $40,600 from an agency, median near $10,900**; custom hotel builds are commonly quoted at $10,000 to $50,000. The things that move the price most are the **booking-engine integration, professional photography, custom design, and accessibility**. A typical build takes 5 to 14 weeks, mostly waiting on content and revisions. These are US figures; price locally, but the *value stack* below is what clients perceive as worth $10k.

**Value stack (aim to deliver all of it):**
1. Custom visual identity and layout (not a template), with one signature interaction.
2. Real photography (budget for a shoot or a good photographer; effects cannot rescue weak photos).
3. A frictionless direct-booking path (WhatsApp prefill, rooms, rates, availability enquiry), with a clear call to action everywhere.
4. Speed: fast on cheap phones and slow data; test on throttled mobile.
5. Accessibility: keyboard use, contrast, reduced motion, alt text.
6. SEO and discoverability: structured data (LodgingBusiness), sitemap, titles, descriptions, local business signals.
7. Trust and legal basics: privacy page, honest content, real details only.
8. A handover: simple edit instructions, analytics, and a follow-up plan.
9. Bilingual or local-language support where the audience needs it.

## 7. Submitting for awards (optional, and it costs money)

- **Awwwards:** about 65 per site (one source says 65 euro); a yearly plan lists about 165 for several submissions. Approval can take up to a week. Refund window: 5 days after submission if the service did not match the proposal. They do not accept template submissions.
- **CSS Design Awards:** about $50 per submission **(check)**. Best first target for small teams: nomination news within about 24 hours.
- **CSS Winner:** about $15, refunded if rejected.
- **The FWA:** no price published; every entry gets a written critique. Favours experimental and WebGL work.
- Suggested path: CSS Design Awards first, then use that credibility for Awwwards and FWA. Best months to submit: February to April and September to November; avoid late December and January.
- Awards are marketing, not income. Some programs charge extra for winner packages; read the terms first. Never promise a client an award.

## 8. Quick wins to apply to existing sites (no new libraries)

1. Replace hand-written scroll listeners with native `animation-timeline: view()` where the effect is simple (fades, parallax, progress bars). Keep the JS version as fallback if a client has older browsers.
2. Add `@view-transition { navigation: auto; }` and name the hero image for a morph between pages.
3. Add a Speculation Rules block for the main navigation links.
4. Keep OKLCH colour tokens for smoother gradients on new work.
5. Audit every site against `CHECKLISTS.md` section B before pitching.

## Sources checked (22 Dec 2026)

GSAP / Webflow announcement and GSAP licence page (free, commercial use, 30 Apr 2025) · Lenis repository (MIT, usage and limits) · Awwwards annual awards pages and several 2026 review articles (Lando Norris and Messenger stacks) · coroboros/research "Award-Winning Websites 2025 to 2030" reference (secondary source, rich on techniques; its claim that GSAP became free in "late 2024" conflicts with GSAP's own licence date, so the official date is used) · "Award Winning Websites (2026): 12 Winners Measured Live" (page weights, usability scores) · web.dev "New to the web platform in October 2026" and InfoQ on Firefox 159 (scroll-driven animations Baseline) · three.js manual and release news (WebGPURenderer, r186) · Unicorn Studio docs and reviews · Rive and Spline pricing comparison sites (inconsistent) · hotel website cost guides (Hooray Agency, projectcostestimator.com) · Awwwards, CSS Design Awards, CSS Winner, FWA fee listings (third-party directories).
