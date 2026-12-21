# Site: Pleasant Comfort Accommodation, Kimana

- **Repo:** `Ricky112-creator/Pleasant-C.` (the name ends in a dot, so the clone URL ends `Pleasant-C..git`). The repo is public.
- **Live:** `https://pleasantcomfortkimana.pages.dev` (Cloudflare Pages, no build step, framework preset None).
- **What it is:** bed and breakfast guest house in Kimana. Booking happens by WhatsApp (prefilled message), no server.
- **Last verified:** 22 December 2026. Another Claude session was working on this repo on that date; pull before touching it and ask the owner whether it is free.

## Stack and conventions

- Files: `index.html rooms.html info.html contact.html privacy.html 404.html`, `assets/app.js`, `assets/style.css`, `assets/img/*.jpg`, `assets/fonts/`, `assets/icons/`, `manifest.webmanifest`.
- `assets/app.js` is one big IIFE with helpers `$ $$ fine rm toast wa tr SW setLang`. Blocks are appended at the end, labelled `/* vN ... */`. Wrap new effects in their own `(function(){})();`.
- CSS tokens on `:root`: `--bg --fg --mut --acc --on --gold --card --line --ease`, plus `--sunset` driven by scroll. Dark theme via `data-theme="dark"` and the device setting. **Theme follows the visitor's device setting by default; the owner chose that, so do not force light or dark.**
- Swahili/English toggle: English is the default; Swahili text lives in the `SW` dictionary in `app.js` (machine-written, needs a native speaker's check).
- Photos are small (about 294x220); the polaroid frames hide their softness. Better photos of the building and sign are the biggest upgrade available.
- No cookies of its own. Browser storage used: theme choice, language choice, "intro seen". The Google Maps embed is disclosed on the privacy page.
- Fonts: Caveat (handwriting) is self-hosted as an 18 KB subset in `assets/fonts/` and loads only on Guest info.

## Effects built (as of the date above)

- **Hero:** colour-reveal cursor spotlight on a greyscale photo, image trail (the owner asked for it to stay), scrambled headline, video-style photo slideshow with chapter bar and pause, swipe to change photo on phones, intro curtain, pond ripple on click or tap.
- **Home:** pinned horizontal gallery, expanding image accordion, count-up stats, scroll-driven text, stacking cards, magnetic and text-roll buttons, reveal footer (desktop), silk lines behind the closing call to action.
- **Rooms:** 3D carousel ("A look inside") with swipe, arrows, keyboard and lightbox.
- **Book page:** WhatsApp quick-question chips, prefilled WhatsApp form, nights counter, copy-number toast.
- **Guest info:** "Your welcome booklet", a real book (two-page spread on desktop with hardcover, spine, ribbon bookmark and taped polaroids; single page on phones). Turned pages never vanish; they stack. Drag, click, arrows, swipe and keyboard all turn pages. First visit to each page it is written by a real fountain pen (SVG pen, ink dries, ticks pop in, handwritten captions). Plays once per page; reduced motion, no-JS and print show everything.
- **Site-wide:** sunset scroll (accent colour shifts with scroll), pour scroll vial (desktop), flashlight mode (desktop button, Esc exits), follow-text cursor ring ("View"), liquid glass buttons and toasts, Swahili/English toggle, light/dark theme button, scroll progress, back-to-top, view transitions, print styles, skip link, breadcrumbs and LodgingBusiness schema, installable "add to home screen" (manifest and icons), custom 404 with glass shatter, full-screen mobile menu (`#sheet`, a body child) with call, directions, share and save-contact buttons, bottom Book button that hides near the closing section.

## Pending ideas

- Real photos (building, sign, rooms) and hero video clips; then liquid distortion and particle portrait become worthwhile.
- Pen-follow on list lines (the pen currently writes titles only).
- Swahili alt text and aria-labels for photos; native-speaker review of the Swahili.
- Terms and refund pages: **wait for the owner's real policy** from the guest house owner.

## Lessons from this site

- A top-level variable named `cur` was reused by the hero slideshow and broke the theme button. Search before naming.
- A fixed menu inside the sticky blurred header got clipped on iPhone; the menu now lives on `body`.
- A CSS font URL was written relative to the page instead of the stylesheet and 404ed.
- The owner asked a question ("and removed the photo trail???") and it was treated as an instruction. Questions are questions.
