# Lovable build brief — Materuni Hosts prototype

Create a high-fidelity responsive prototype for Materuni Hosts, a **Village Life Sharing Platform** rooted in Materuni Village, Kilimanjaro, Tanzania.

## Non-negotiable safety rules
- This is a prototype only. Do not publish, connect a custom domain, deploy to production, change DNS, or modify the existing GitHub production repository.
- Do not create a new backend, migrate data, or enable Lovable Cloud. The existing Supabase project remains the source of truth for future integration.
- For this prototype use realistic-looking but clearly fictional demo data. No real guest names, phone numbers, bookings, emails, payment records, credentials, or private data.
- Do not implement data writes. Buttons and forms may show prototype-only success states; label all sample data as DEMO.
- Never put Supabase service-role keys, provider secrets, or privileged tokens in frontend code.
- The existing live site is Astro static output; this Lovable app is a visual/UX proof of concept, not a direct import or replacement.

## Brand system
- Deep Forest #1A3322, Warm Ivory #FAF7F2, Soft Sand #E6DFD3, Muted Gold #C5A059 (accent only, never small gold text on ivory), Deep Charcoal #242421.
- Cormorant Garamond for editorial headings; Manrope for body, navigation, forms and buttons.
- Combined Handcraft Heritage: refined, warm, human, calm, crafted. Use subtle woven texture, hand-drawn route/map accents, generous whitespace and authentic local photography placeholders. Do not use stock safari vehicles, luxury-safari clichés, generic AI travel imagery, gradients everywhere, emoji, or extra colors.
- Do not position Materuni Hosts as luxury, a safari marketplace, broker/dalali or join-a-tour platform.

## Prototype A: central Business OS
Design one unified command center with one left navigation and a mobile bottom/scroll navigation:
- Overview
- Bookings
- Guest inbox
- Availability
- Experiences & prices
- Website content
- Photography & media
- SEO studio
- Marketing
- Analytics
- Operations & documents
- Settings & approvals

The overview should have:
- Header “Materuni Hosts” and “Your village business, in one calm workspace”.
- Clear DEMO label.
- Four illustrative KPI cards: booking requests, pending confirmations, upcoming visits, website enquiries. Use sample values marked DEMO, not claimed real metrics.
- “Needs your attention” task list.
- Recent activity panel with fictional entries.
- Quick actions: review booking request, edit experience, scan website, draft a story.
- Unified navigation; do not show two dashboards or links labelled “Public Website Dashboard” vs “Business OS”.

Use accessible contrast, keyboard focus, clear loading/empty/error states and touch targets of at least 44px. Responsive layout for 360px mobile first.

## Prototype B: public homepage concept
A warm editorial landing page:
- Hero: “Experience Materuni through the people who call it home.”
- Supporting text about Chagga traditions, waterfall walks, coffee and local food.
- Primary CTA “Explore village experiences”; secondary “Meet the hosts”.
- Experience cards of equal visual importance: Waterfall & Chagga Village ($40), Traditional Chagga Coffee ($36), Cooking Class ($49), Materuni & Moshi Town ($52), Materuni & Rau Forest ($58), Overnight Village ($90). Do not invent TZS for overnight.
- Editorial sections: local hosts, living Chagga heritage, how a visit works, practical information and FAQs.
- Make the request-first booking model clear: sending a request does not itself confirm a booking.
- Use real photography only if supplied; otherwise use neutral image placeholders labelled “Replace with authentic Materuni photo”.

## Engineering constraints for any future integration
- Keep all current URL paths and SEO signals. No route deletion or slug changes.
- Existing Supabase Auth, database tables, RLS, Storage bucket and Edge Functions must remain unchanged.
- Keep public publishable key only in client configuration; privileged secrets server-side.
- Do not create replacement tables or seed the live database.
- Build a clear adapter layer so existing Astro/Supabase contracts can be integrated later without rewriting business logic.
- No production publish. Deliver preview screenshots/preview URL only.
