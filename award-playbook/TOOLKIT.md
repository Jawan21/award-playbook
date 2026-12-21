# Toolkit for award-level sites

Checked 22 December 2026. **[C]** = licence, price or support checked online that day. **[K]** = from Claude's general knowledge; confirm licence and version before a paid job.

## Rule for using this file
Pick **at most one tool per job**, and only when plain CSS/JS cannot do it. Most client sites are static with no build step: load a pinned version or self-host it. Read section 3 of the playbook first.

## 1. Start with the browser (0 KB)
| Tool | Use | Note |
|---|---|---|
| CSS scroll-driven animations | Progress bars, reveals, parallax | [C] All major engines since Firefox 159 (Oct 2026). Older browsers need a static fallback |
| View Transitions | Page-to-page morphs | [K] Already used on Pleasant Comfort; treat as progressive enhancement |
| Scroll-triggered CSS animations | Fire on entering view | [C] Chrome/Edge only so far. Keep IntersectionObserver |

## 2. Motion
| Tool | Use | Cost / licence |
|---|---|---|
| [GSAP](https://gsap.com) | Timelines, ScrollTrigger, SplitText, Flip, MorphSVG | [C] Free incl. all plugins, commercial use. Own licence, not MIT |
| [Lenis](https://github.com/darkroomengineering/lenis) | Smooth scroll, pairs with ScrollTrigger | [K] MIT. Changes scroll feel: desktop only, test keyboard and anchors |
| [Motion](https://motion.dev) | Small animations, React projects | [K] MIT core |
| [Anime.js](https://animejs.com) | Lightweight GSAP alternative | [K] MIT |
| [Swup](https://swup.js.org) | Page transitions on multi-page sites | [K] MIT. Try View Transitions first |

## 3. 3D and shaders
| Tool | Use | Cost / licence |
|---|---|---|
| [three.js](https://threejs.org) | Full 3D scenes | [K] MIT. Heavy; lazy-load |
| [OGL](https://github.com/oframe/ogl) | One small shader effect (distortion, ripple) | [K] Open source, much lighter than three.js |
| [Unicorn Studio](https://www.unicorn.studio/docs/pricing/) | No-code WebGL backgrounds | [C] **Free plan is non-commercial and branded.** Client sites need Legend: $168/year or $20/month |
| [Spline](https://spline.design) | No-code 3D | [K] Check plan terms and file weight |
| [Blender](https://www.blender.org) | Model and render your own | [K] Free |
| [glTF Transform](https://gltf-transform.dev) | Compress 3D models | [K] MIT |

## 4. Illustration, timeline and sound
| Tool | Use | Cost / licence |
|---|---|---|
| [Rive](https://rive.app/pricing) | Interactive characters, icons | [C] Free exports show a Rive splash screen; from $9/seat/month (yearly billing) to remove it |
| [Lottie](https://airbnb.io/lottie/) | Play exported animations | [K] Open player; each animation file has its own licence |
| [Theatre.js](https://www.theatrejs.com) | Visual timeline for 3D | [K] Check licence and maintenance first |
| [Howler.js](https://howlerjs.com) | Sound | [K] MIT. Off by default, visible mute |

## 5. Type and images
| Tool | Use | Cost / licence |
|---|---|---|
| [Fontshare](https://www.fontshare.com/licenses/itf-ffl) | Display fonts beyond the usual | [C] Free commercial use and self-hosting on your own sites. You may not hand FFL font files to others; have the client download their own if they take over the files |
| [Google Fonts](https://fonts.google.com) | Open fonts, self-host | [K] |
| pyftsubset (fonttools) | Shrink font files | [K] Already in the playbook. Check the licence allows modifying |
| [Squoosh](https://squoosh.app) | AVIF/WebP images | [K] Free |
| [FFmpeg](https://ffmpeg.org) | Compress hero video | [K] Free |

## 6. Proof before launch
| Tool | Checks |
|---|---|
| [PageSpeed Insights](https://pagespeed.web.dev) | [K] Core Web Vitals |
| [WebPageTest](https://www.webpagetest.org) | [K] Slow-network phone loading |
| [axe DevTools](https://www.deque.com/axe/devtools/) | [K] Accessibility |
| Playwright | Already in playbook section 6 |

## 7. Study
- [Codrops](https://tympanus.net/codrops/): tutorials with code; check each demo's licence. [K]
- [Awwwards](https://www.awwwards.com), [Godly](https://godly.website), [Land-book](https://land-book.com): references. Borrow principles, never copy a design. [K]

## 8. How Awwwards scores ([C], [source](https://awwwards.com/about-evaluation))
Design 40%, Usability 30%, Creativity 20%, Content 10%.
So effects are the smaller part. Design plus usability is 70%.

## 9. Pick by site, then implement
Pick what fits, build it following the playbook. Effect names refer to `EFFECTS-CATALOG.md`.

| Site | Tools | Effects that fit |
|---|---|---|
| Guest house, hotel | CSS scroll animations, GSAP | Mask reveal, image accordion, pond ripple, book flip, sunset scroll |
| Restaurant, butchery | GSAP, Lenis | Kinetic typography, stacking cards, image trail, split-flap menu |
| Agency, portfolio | GSAP, Lenis, OGL | Liquid distortion, cursor reveal, horizontal scroll, curved wipe |
| Product, shop | three.js, glTF Transform | 3D product flip, exploded view, scroll 3D |
| SaaS, trading, fintech | Motion or GSAP | Count-up, line draw, scrollytelling, magnetic button |
| Events, launches | GSAP, Howler.js | Particle disintegration, hyperspace tunnel, timed card opening |
