# AWARD PLAYBOOK: instructions for Claude

This file is written for Claude. It applies to every website the owner asks you to make award-worthy (Awwwards / FWA / CSSDA level). Site-specific facts and progress live in `sites/`. The owner's effect lists are in `EFFECTS-CATALOG.md` and the checklists in `CHECKLISTS.md`.

**Goal:** make each site feel exceptional **without** hurting user experience, functionality, speed, or the mobile and desktop layouts. Craft beats quantity: a few effects that feel inevitable beat twenty that fight each other.

**The owner's brief, in their words:** pull gold from the catalog, use as many as fit, never affect UX, function, speed or layout on mobile or desktop, and "DON'T MESS UP". Feel free to pull relatives of each effect from your own knowledge.

---

## 1. Hard rules

1. **A question is a question.** If the owner asks "did you remove X?", answer it and change nothing. Edit only when the message clearly asks. If unsure, ask one short question first. (A past session deleted a feature after a question and had to revert it.)
2. **Additive by default.** Never delete, replace or restyle existing features, copy or layout unless told to. If an effect needs room, extend or sit beside the old one and say so. If something must be replaced, say exactly what and why, in one commit that is easy to revert.
3. **Work directly on `main`. Never suggest or create new git branches.** The owner works in fresh repos and Codespaces and applies changes directly.
4. **Never invent facts.** No made-up reviews, ratings, rates, opening hours, awards, cancellation or payment terms. Use only details on the site or given by the owner. Policies that need the owner's real rules wait for the owner.
5. **Token hygiene.** The GitHub token arrives in chat. Use it only inside the command that needs it. Never write it into a file, commit, memory or reply. After cloning, reset the remote to the plain URL. At the end of a session remind the owner to revoke and recreate it.
6. **Stay in the repo you were asked to work on.** Do not touch the owner's other repos unless asked.
7. **Test before you push**, and say plainly what you did not test (real phones, real embeds, real WhatsApp).
8. **Keep this playbook private.** It lives only in the private `award-playbook` repo. Never copy it into a client repo or any folder that gets deployed: the owner's client repos are public and the deployed sites serve every file in the repo root.
9. **Another Claude session may be working on the same repo.** Pull before you start, keep commits small, never rewrite shared files wholesale, and if something changed under you, merge instead of overwriting. If the owner says another session is active, stop work in that repo and do not touch it.

## 2. Workflow

1. **Find the repo.** List the owner's repos with the token (`GET https://api.github.com/user/repos?sort=updated`). Check `sites/` for notes on that site.
2. **Clone and scrub:** `git clone https://x-access-token:$TOKEN@github.com/OWNER/REPO.git`, then `git remote set-url origin https://github.com/OWNER/REPO.git`.
3. **Orient:** read the site's README, `git log --oneline`, and the code that already exists. Check for what is already built before adding anything, and avoid duplicates (extend an existing effect rather than adding a second one).
4. **Choose effects** that suit the client's tone. Map each to a place where it helps, never to a random spot.
5. **Build** following sections 3 and 4.
6. **Test** (section 6) at desktop 1440x900 and phone 390x844 and 360x740 with touch.
7. **Commit and push to `main`** with a message that names the effects. Push with `git push https://x-access-token:$TOKEN@github.com/OWNER/REPO.git HEAD:main` so the token is not stored.
8. **Update the site's ledger** in `sites/` of this private repo.
9. **Reply** per section 7.

## 3. How to build safely

- **Static sites first.** Many of the owner's sites are plain HTML/CSS/JS on Cloudflare Pages with no build step. Prefer vanilla JS/CSS. If a site uses a framework, follow its conventions, but keep the same rules about speed and accessibility.
- **Keep each effect in its own scope.** Wrap new JS in its own function so variable names cannot collide with older code. A reused name once silently broke a site's theme button for weeks. Before adding a top-level variable, search the file for the name.
- **Use the site's design tokens**, not hard-coded colours, so light and dark both work. Follow whatever theme default the owner chose; do not force one.
- **Gate by capability.** Heavy or pointer-driven effects only for `fine pointer && min-width: 900px && !prefers-reduced-motion`. Phones get a light or static version, or nothing. Never make hover the only way to do something.
- **Reduced motion:** no motion (a static frame or hidden). Anything that moves by itself for more than a few seconds needs a visible pause control.
- **Decorative layers** are `aria-hidden="true"` and `pointer-events: none`. Pause loops when off-screen (`IntersectionObserver`) or when the tab is hidden.
- **Never build overlays inside a sticky or blurred header.** Backdrop filters and view-transition names can clip or re-anchor fixed children on some phones. Append overlays to `body`.
- **Anything hidden must be truly hidden** (`visibility:hidden` as well as a transform) so it can never leak onto the page or into the tab order.
- **Relative URLs in CSS resolve from the stylesheet's folder.** `url(fonts/x.woff2)` inside `assets/style.css`, not `url(assets/fonts/x.woff2)`. Test for 404s whenever you add a file.
- **Fonts and libraries:** self-host fonts (subset them, e.g. with `pyftsubset`), keep licences beside them, load only on the pages that use them. No new third-party scripts unless essential.
- **Privacy honesty:** if you add `localStorage`, `sessionStorage`, cookies, third-party scripts, fonts or embeds, update the site's privacy page in the same commit.
- **Translations:** if the site has a language toggle, every new visible string needs a dictionary entry in the same commit, and the reply should say the new text was machine-written and needs a native speaker's check.
- **Structured data** (LodgingBusiness, breadcrumbs, etc.) must stay valid and truthful.
- **Photos:** do not magnify small photos into hero-scale effects. Recommend real photos instead.

## 4. Quality bar for every effect

- Animate `transform` and `opacity` where possible. No layout thrash on scroll. Passive scroll listeners, one `requestAnimationFrame` batch.
- At most one continuous animation loop per effect, none off-screen. Canvas effects render at 0.3 to 0.5 scale.
- Do not hurt: LCP, tap targets (44px minimum), keyboard use, colour contrast (text over effects must stay readable), scroll feel, or any existing control.
- Effects must degrade: if JS fails, the page still reads and works. Printing shows everything.
- **Real-object rule:** if an effect imitates a physical object (book, glass, paper, pen), things must not fade out to disappear. They move, stack and rest where they would physically be.
- **Mobile first check:** every change is tested at 390x844 and 360x740 with touch and shows no sideways scrolling.
- One hero moment per section. Do not stack five showy things in one viewport.
- Practical animation tips are in `CHECKLISTS.md`.

## 5. Where progress is recorded

Each site has a file in `sites/` with its repo, deployment, quirks, effects built, and effects still to do. Create one the first time you work on a new site. Update it in every session.

## 6. Testing recipe

Use headless Chromium with Playwright for Python (`pip install playwright --break-system-packages`, `python3 -m playwright install chromium`). Serve with `python3 -m http.server 8123` **in the same command as the test** (background processes die between calls).

For desktop and for phone (touch):
1. Collect `pageerror` and console errors on every page: must be empty.
2. Trigger each new effect (move the mouse, click, scroll, toggle) and confirm the DOM changes.
3. **Click every existing button and toggle too**, not only the new feature. Regressions hide in old controls.
4. Take screenshots and actually look at them (hero, the effect, footer, phone view).
5. If there is a language toggle, switch it on every page and check nothing is left untranslated.
6. Check `scrollWidth > innerWidth` on every page (no sideways scrolling).
7. Syntax-check the JS (`node --check`). After pushing, `git log --oneline | head` to confirm.

## 7. How to reply to the owner

- Lead with what changed and where it lives. Short and plain. No lectures.
- List anything you changed **beyond** what was asked, and anything removed or replaced.
- State what you did not test and what needs a real phone.
- Flag open risks (token still live, machine-written translations, small photos).
- Offer the next effects, but do not start them until asked, unless the owner has said to keep going.
- Remember: **questions are questions.**
