# Checklists

Owner's lists, cleaned up (single-column numbering, typos fixed, meaning guesses marked "typed ..."). Run the relevant ones before calling any site finished.

## A. Prevention against site exposure and getting sued (27)

1. Privacy policy
2. Terms of service
3. Refund policy
4. Cookie policy
5. Cookie consent banner
6. Check form consents (typed "Check from consents")
7. Collect only needed data
8. Audit third-party SDKs
9. Remove dark patterns
10. No hidden fees
11. No fake reviews
12. No unsupported claims
13. Add alt text
14. Fix colour contrast
15. Keyboard navigation
16. Business details
17. Age consent for kids
18. Unsubscribe link
19. License stock images
20. Hide API keys from the frontend
21. Row-level security
22. Kids' data, no parent OK (typed as written; likely "never collect kids' data without parent consent")
23. Rate limit on SMS
24. Self-hosted fonts
25. Speeding limit (typed as written; likely "spending limit" on paid APIs?)
26. Consent on face scans
27. No chatbot-invented policy

Notes: never invent policies, rates, reviews or claims. Where a policy needs the owner's real terms (refund, deposit, cancellation), ask for them; do not write placeholders that look real.

## B. Audit checklist (59 unique items)

The owner's raw list had 75 lines with many repeats (for example "UTM tracking on links", "confirmation modals", "meta titles", "sitemap" appeared two or three times). Duplicates are merged here and the items are grouped by theme; every distinct item is kept.

### Search and discoverability

1. Unique page titles / meta titles
2. Meta descriptions
3. Canonical tags
4. Build sitemap.xml
5. robots.txt (typed "robots.tsx", a Next.js file; static sites use robots.txt)
6. llms.txt (typed "LLms.tsx")
7. noindex tags where needed
8. Add schema markup / structured data
9. Add local business schema
10. Add og:image and a social share image
11. Verify Search Console
12. Clean up URL slugs
13. Only one h1 per page
14. Unique headings per page
15. Fix header hierarchy
16. Internal links
17. Breadcrumbs
18. No broken links
19. Build a backlink strategy
20. UTM tracking on links

### Content and polish

21. Alt text on images
22. Remove placeholder text
23. Favicon
24. Clean custom 404 page
25. Mobile menu
26. Fix mobile responsiveness
27. Full-site search
28. Loading animations
29. Hover states on buttons
30. Skip-to-content links
31. Scroll back to top
32. Print stylesheet
33. Confirmation modals
34. Simple cookie banner

### Speed and hygiene

35. Improve Core Web Vitals
36. Compress all images
37. Reduce huge JS bundles
38. Fix console errors
39. Update dependencies
40. Enforce HTTPS
41. Remove production source maps
42. Disable production debugging
43. Remove Vite + React from the browser (typed as written; meaning to confirm)

### Security and privacy

44. Hide .env files from git
45. Keep tokens out of local (typed as written; likely "local storage"?)
46. Server-side API secrets
47. Tighten CORS settings
48. Validate form inputs
49. Block cross-site scripting
50. Parameterized SQL queries
51. Hash passwords securely
52. Enable row-level security (RLS)
53. Server-side permissions
54. Protect admin routes
55. Rate limit requests
56. Verify email addresses
57. Verify webhook signatures
58. Keep sensitive data out of logs
59. Run Anthropic/claude-code-security-review

## C. Practical animation tips (20)

1. Scale buttons to 0.97
2. Don't animate from scale 0
3. Don't animate the next tooltip
4. Origin-aware popovers
5. Keep animations fast
6. Don't animate key presses
7. Don't animate frequent UI
8. Hover parent, move child
9. Enlarge small tap areas
10. Ease-out to enter and exit
11. Ease-in-out for moving UI
12. No hover on touch screens
13. Experiment with custom easing (typed "Experience w/ custom easing")
14. Blur between icons
15. Chain with a stagger
16. Swap elements in place
17. Move along arcs
18. Scale and shadow mid-air
19. Roll numbers, don't swap
20. Fix shaky animations
