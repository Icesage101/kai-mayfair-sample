# Kai Mayfair: sample website notes

## Business (verified facts only)
- Kai Mayfair, fine dining restaurant, 65 South Audley Street, Mayfair, London W1K 2QU
- Phone: 020 7493 8988. Email: reservations@kaimayfair.co.uk (listed as the general enquiries address). Instagram: @kaimayfair
- Small independent destination restaurant serving Liberated Nanyang Chinese cooking: cuisine founded in Nanyang Chinese cooking, from the South Seas of China, respectful of the flavours from its Chinese heritage but not bound by it, with a menu primarily of specialities unique to Kai
- Desserts are a key part of the meal, using ingredients synonymous with the Nanyang region like pandan and durian
- Roasted Peking Duck in 2 Courses is a standout dish on the current menu
- The restaurant dates its story to 1978. Executive chef: Alex Chow
- Held a Michelin star for fifteen years. Number 81 in Harden's Top 100 restaurants in the UK for 2026
- Hours: lunch daily 12:00 to 2:30pm; dinner daily 6:00 to 10:00pm; The Chinese Whispers Afternoon Tea Wednesday to Sunday 3:00 to 4:30pm
- Maximum table size of 8. Private party facilities available. Dress code: Smart Casual. Gift vouchers available
- Late changes inside 24 hours carry a 60 pounds per person charge
- Booking gap the sample is built around: reservations go by phone or email, and there is no online table booking on the restaurant's own site, so every booking starts as a phone call or an unstructured email. This sample adds the structured reservation the business is missing.
- Sources checked 2026-12-09: kaimayfair.co.uk via mayfair-london.co.uk (hours, phone, email, history), opentable.com/kai (cuisine description, star history, max table size, chef, dress code), topratedplaces.com (Harden's 2026 position, tea times)

## Archetype
F4 Full-Screen Chapters (Lookbook), from ~/workspace/brainstorm/FORMAT-LIBRARY.md. Every section is exactly one viewport, scroll-snapped like slides in a lookbook: one dish, one room, one line of copy per screen. Dot navigation on the side, keyboard friendly with arrow keys. Almost no text per screen. The reservation chapter is the final slide.

## References studied (2026-12-09)
1. Ammolite, Europa Park (Colorlib restaurant list): a two star Michelin restaurant whose site is a full screen layout with quality images, a reservation form and GSAP animation. Took from it the full-bleed one image per screen approach.
2. Ember and Oak, Max Digital Edge: a cinematic dark mode dining experience where the menu unfolds like a tasting course, each course its own staged scene with oversized serif billing. Took from it the course by course pacing, one scene per idea, with the reservation as the payoff.
3. Canlis, Seattle (Zarla fine dining list): the name set in glass thin capitals behind a photograph of the house at dusk, reservation first in the nav, credentials shown rather than claimed. Took from it the quiet opening screen and the reservation link always in reach.
- Note: godly.website now redirects to recent.design. Jiro was not used; it is paid.

## One big idea
One dish, one screen. The visitor eats with their eyes one course at a time, the way a tasting menu arrives, and the reservation is the last course. Nothing competes with the plate on any screen.

## Palette
One palette, one accent, chosen to differ from recent samples (deep teal/sand/brass, charcoal/champagne, warm clay/cream/deep green, sage/ivory/plum, warm white/teal/coral, midnight green/brass, jade/ivory, black/warm white/signal orange, porcelain/deep plum, warm paper/ink/ultramarine, deep burgundy/cream/brass, warm paper/ink/oxblood, ink navy/warm white/buoy red, pale lilac grey/charcoal/soft rose, plum/blush/chartreuse, umber/warm paper/palm green):
- Near black ink #12100E (page background, dark chapters)
- Ivory #F5F0E6 (light chapters, text on dark)
- Lacquer gold accent #C8A24A (the one accent: kickers, buttons, dot nav, chapter numbers)
- Muted stone #8C8578 (secondary text)
- Deep ink #1C1915 for the reservation chapter, 20px card radii, layered soft shadows.

## Type pairing
- Display: Cormorant Garamond, a light elegant serif with italics, for the KAI wordmark, chapter headlines and numbers. Chosen for the fine dining room feel; the italic accent word on each screen is the whole decoration.
- Body and labels: Manrope, for copy, labels, form text and the reservation summary. The clean grotesque keeps the big serif readable at small sizes.

## Motion
Motion floor (runs on load, no scroll or hover needed):
- Continuous slow Ken Burns zoom on every chapter photograph (28 to 34s ease-in-out infinite alternate).
- Continuously rotating gold seal on the cover (40s linear infinite, counter rotating text inside so the words stay upright).
- Pulsing scroll cue with a looping gold line (2.4s ease-in-out infinite).
Plus, at least three visible effects from the standard: count-up numbers (15 years, No. 81, 8 guests), button shine sweep plus 0.96 press, smooth FAQ opening (grid-template-rows animation), chapter reveals on scroll.
- No GSAP on this build: the F4 archetype is carried by CSS scroll snap and CSS loops, so no library is needed. Initial animation states are set in JS only, so content stays visible if JS fails. prefers-reduced-motion fully respected: CSS loops stop, scroll snap is disabled, count-ups jump to final values, smooth scroll becomes instant, keyboard navigation still works.
- Finishing pass: better-ui and better-motion numerical rules applied as polish only: press scale 0.96 on every button over 150ms ease-out, enter 300ms ease-out with 12px translateY, exits 150ms, hover styles gated behind @media (hover: hover), 1px image outlines in oklch white 10 percent on the dark chapters.

## Booking flow
Shaped to the archetype: the reservation is the final slide, a full chapter of its own.
- Party size stepper (1 to 8, the published maximum table size), date picker (past dates blocked), sitting picker (lunch, afternoon tea and dinner sittings matching published hours), occasion picker (birthday, anniversary, business meal, private party enquiry).
- Name, phone and email (required), dietary needs or requests (optional).
- Running summary line under the form, updated live as choices change.
- Route: the business publishes email as its reservations route and no WhatsApp number is confirmed, so submitting composes an email to reservations@kaimayfair.co.uk with the full request and opens the visitor's mail app, and shows the reference on screen in the confirmation panel.
- Booking reference format: KAI-YYMMDD-XXXX (for example KAI-261209-4821), four random digits, generated on submit.
- The 60 pounds per person late change charge is stated on the reservation chapter and in the FAQ, and repeated in the email body.

## Honesty notes
- No menu prices invented anywhere. The page says "Confirm price on enquiry" and the FAQ explains that menus are confirmed on booking. The only money figure on the page is the published 60 pounds per person late change charge.
- The Michelin wording is the restaurant's own: held a Michelin star for fifteen years. It is not presented as a current star, and the Harden's position is dated 2026.
- No testimonials or reviews invented. The 4.7 rating from review sites is not shown, because the restaurant's own site does not publish it.
- No opening hours invented: the hours table uses the published hours from the restaurant's own listings.
- Photos are generic Unsplash fine dining and restaurant photos, all verified returning HTTP 200 on 2026-12-09, captioned in the footer as illustrative stock images, not photos of Kai Mayfair.
- Footer credit: "Sample website built by Villesage" as plain text, no link.
- No em dashes or en dashes anywhere in the copy.

## Sample v2 checklist
- Sticky nav: replaced by the fixed top bar with wordmark and reserve link, plus fixed dot navigation, which fits the F4 archetype.
- Service filter tabs: not applicable to a one dish per screen lookbook; the chapters are the navigation.
- Working FAQ accordion (one open at a time, aria-expanded): yes, on the Visit chapter.
- Booking form that composes a message: yes, email with reference.
- Floating contact button: the fixed top bar reserve link serves this role on every screen.
- Testimonials/reviews sections: omitted deliberately, none real exist on the restaurant's own site.
- Scroll animations: yes, scroll snap chapters, Ken Burns loops, reveals, count-ups.
- Mobile menu: not needed; dot nav hides on mobile and chapters scroll naturally.
- Meta and OG tags: yes, plus theme color and inline SVG favicon.
- Single self-contained index.html, only external requests are Google Fonts and Unsplash images.

## Deploy
- Repo: https://github.com/Icesage101/kai-mayfair-sample
- Live: https://icesage101.github.io/kai-mayfair-sample/
