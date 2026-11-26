# Website corrections — Sharath review (20 Nov 2026)

All 29 review points plus the new "Pantheon in Action" section. CSS changes are in
`style/design-system.css` (block "WEBSITE CORRECTIONS"); JS additions are at the end of `script/main.js`.

## Site-wide (header + footer on all pages)
1. Header shows the logo only (wordmark removed), left-aligned with the page content at every width.
2. Header is fixed: it no longer scrolls away. Content behind it is blurred (frosted glass).
6. Footer LinkedIn icon is the real LinkedIn mark; on hover the whole icon turns LinkedIn blue. Links to linkedin.com/company/aser-ai.
7. Footer wordmark removed; logo only.
8. Footer phone / email / location use the same line icons as the Contact page.
9. Footer tagline is now "From Risk Visibility to Risk Foresight".
16. Footer logo is the same size on every page (R&D included).

## Home
3. "How ASER AI delivers": the output dots now sit on the bottom edge of ASER PANTHEON, exactly where the 4 lines to the cards start.
4. Our Ecosystem logos shown in their original colours on white tiles.
5. "Prioritise" in the closing band is no longer highlighted.

## Platform
10. Hero: the "Time to act" dot sits on the top line, with the label above it.
11. Architecture arrows are drawn from the real card positions, so they stop at the card edges and never overlap.
12. All 19 icons (3 inputs, 3 Pantheon modules, 4 outcomes, 6 capabilities, 3 BESS tags) redrawn as matching line icons for their text.
NEW. "Aser Pantheon in action" section between Architecture and Capabilities: 11 dashboard screens in the given order, each with its one-liner above the image. Tabs, arrows, keyboard, swipe, auto-advance (pauses on hover). Hero "See Pantheon in Action" button now scrolls to it. Images: `assets/images/platform-demo/` (WebP).

## Battery Energy Storage System
13. Hero lines start at the BESS unit and flow out to each dashboard; battery-health panel sits on its connection point; the separate dotted line on Performance Outlook removed; mini-charts draw forward, fade, and restart (no reverse).
15/17/19. Closing line "Anticipate risk. Prioritise action. Protect value." uses one style everywhere (under the button, cyan vertical rule), matching The ASER AI Way.

## Insurance Risk Intelligence
14. Hero container redrawn as a proper BESS enclosure (battery cabinet doors with vents and status LEDs, HVAC units on the end wall, plinth). Lines: 4 signals → BESS are static; BESS → Risk profile is an animated dotted line.
15. Closing line moved under the "Discuss a BESS Insurance Pilot" button.

## Research & Development
16. Footer logo size fixed. 17. Closing line added under "Discuss an R&D Collaboration".

## The ASER AI Way
18. "Who we are" uses the meeting-room photo (`aboutAser/aserAbout4.png`). Please confirm this is Baljit's photo — if he supplied a different file, drop it in and update the src.

## Careers
20. Business & Partnerships uses a handshake icon.

## Investors
21. Hero chip reads "Capital & Expertise" only; "Follow-on round · 2025" removed.
22. Repeated "ASER AI is backed by strategic investors…" statement removed.
23. "Follow-on round closed · Dec 2025" chip removed.
24. Closing band uses the home-page structure: "Shape a future where organisations can act before risk becomes loss." + "Connect with ASER AI →".

## Our Leadership
25. New hero heading and intro (2nd line highlighted).
26. "Our Leadership / Experience that moves us forward" heading block removed (profiles kept).
27. Closing band: SEE PANTHEON IN ACTION / See what earlier risk insight makes possible. / intro / Request a Demo →.

## News & Media
28. Closing band: STAY CONNECTED / Follow our progress. Be part of what's next. / intro / Connect with ASER AI.
29. Hero: NEWS & MEDIA / Stories from our work / new intro.

Cache-busting: `main.js` and `design-system.css` links now carry `?v=20261120`.

---

# News & Media update (23 Nov 2026)

10 new stories added at the top of the news grid, in date order (Aug 18 – Nov 10, 2026), each linking to its LinkedIn post:
Telecoms World Asia 2026 (featured card, Bangkok · Thailand), SIEW & ACES 2026, Digital Business Transformation Forum,
InsuranceCom CE 2026, International Impact Forum Zurich (by Jags Rao), Solar & Storage Live Switzerland,
InsurAngels Suisse Plenary, AWS Summit Zurich, EnergyCom 2026 (Events) and Malaysia's LSS6 (Company).
The Venture Client Summit card (Jul 15) is now a regular card. Cache-busting on news-media.html is now `?v=20261123`.

---

# Final updates (26 Nov 2026) — 45 points

New CSS is at the end of `style/design-system.css` (block "FINAL UPDATES — 26 Nov 2026");
new JS at the end of `script/main.js`. Cache-busting on all pages is now `?v=20261126`.

## Site-wide
1. 0–100% loading screen removed from every page (markup and script). Visitors land straight on the page.
2. Netlify branding: the site had no favicon, so browsers showed Netlify's. Added an ASER favicon
   (`favicon.ico`, `assets/images/favicon.png`). The `aser-ai.netlify.app` address itself only goes away
   once a custom domain (e.g. aser.ai) is connected in Netlify → Domain management.
3. Header logo larger (46 → 56 px desktop, 50 tablet, 46 phone).
4. Logo has no hover animation; on the page it links to it scrolls to the top instead of reloading.
10. Section spacing tightened and made consistent on all pages (content sections 64 px, closing bands 80 px).
    Home gap before "How ASER AI delivers" reduced from 232 px to 109 px (−53%).
13. Footer: "Battery Energy Storage Systems".
14. "Insurance Risk Intelligence" in footer and Solutions menu.
15. Footer: +41 79 505 12 74 added first, +60 12 229 9584 kept.
16/21/23/24/26/30/35. Every Request a Demo / pilot / Introduce Yourself / Connect CTA now opens
    `contact.html#contact-form` (the form section). Nav "Contact us" still opens the top of the Contact page.
19. Main page headings in title case on every page.
29. "Research & Development" → "Emerging Use Cases" in nav, footer, page title, eyebrow and About page link.

## Home
5. "Risk Visibility to Risk Foresight." with Visibility and Foresight highlighted. 6. New hero text.
7. "…But can you see what's coming next?" 8. "Changing Risk Profile and Negative Consequences".
9. "Financial Position". 11. "RUL". 12. Third stakeholder (Capital Providers and Asset Lenders);
   stakeholders stacked vertically with matching line icons.

## Platform
17–19. "From Asset Data to Risk Foresight." 20. Sticky slogan bar under the header:
"ASER Pantheon: Anticipate the Unknown. Protect What You Own." 21. Request a Demo → contact form.

## BESS / Insurance / Emerging Use Cases
22. "From Operational Visibility to Performance and Risk Foresight." 23–24. Both CTAs → contact form.
25. "From Asset Signals to Loss Prevention Intelligence." 26. "Discuss an Insurance Operational Pilot";
    both CTAs → contact form. 27. "Loss prevention intelligence" card.
28. "Extending Risk Foresight. Exploring New Possibilities." 30. "Discover Emerging Applications" →
    Emerging Applications section; "Explore an Emerging Application Opportunity" → contact form.

## Company pages
31. "Built on Experience. Driven by Risk Foresight." 32. "Leadership at the Intersection of Energy, Risk and AI."
33. Team CTA: "See how our expertise brings risk foresight to life." + "Explore Pantheon →" (Platform page).
34. "Bring Your Perspective. Help Build Risk Foresight." 35. Introduce Yourself → contact form.
36. "Backed by Partners Who Bring More than Capital."

## News & Media
37. "Stories from Our Journey". 38. "Milestones and moments" heading removed.
39. Right-side hero animation removed; news grid follows the sub-line directly.

## Contact
40. "Let's Talk." 41. Sub-line lists Kuala Lumpur, Singapore, India and Switzerland.
42. "Two Regions, One Team" / "Southeast Asia and Europe". 43. +41 79 505 12 74 added.
44. Headphone icon → phone icon. 45. Closing CTA band removed. (Duplicate spam-trap field also removed.)
