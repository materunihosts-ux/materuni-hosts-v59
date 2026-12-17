# Materuni Hosts — Lovable redesign audit (prototype only)

Audit date: 2026-12-17
Repository: `materunihosts-ux/materuni-hosts-v59`
Base commit: `e7cba1cc8fafbcb19c0b2e57e5860cd3dfbfa73c`
Branch: `lovable-prototype-audit`

## Scope and safety

This is a read-only architecture audit plus static visual prototypes. It does not change `main`, Vercel production, Supabase schema/data, authentication, DNS, or the live domain. The prototype contains illustrative demo metrics only; it is not connected to guest records or the live backend.

## What the repository currently contains

- Public website: Astro 7 static output (`output: static`) and Tailwind is not the core runtime; page styles are authored in Astro/CSS.
- Public homepage: `src/pages/index.astro`; content and experience cards are partly authored as page-level data, with images served from the existing Supabase Storage public bucket and optimized at build time using Astro assets.
- Shared SEO/layout: `src/layouts/SiteLayout.astro`; canonical, robots handling, WebPage and LocalBusiness/TourOperator structured data, social metadata and admin/preview noindex behavior are centralized here.
- Admin website tools: `src/pages/admin/index.astro`, linking content, landing pages, tours/prices, media, business details and settings.
- Business OS: `src/pages/admin/business-os.astro`, linking bookings, guest conversations, availability, commercial operations, marketing/SEO, AI assistant, analytics and approvals.
- SEO work: `src/pages/admin/seo.astro` and related keyword/marketing pages. The crawler and link scanner are browser-side tools; the external link status checks are constrained by CORS.
- Backend configuration: `src/lib/supabase-public.ts`; browser-facing Supabase URL and publishable key only. Never move service-role secrets into client-side Lovable code.
- Booking/availability and admin modules already exist and must be preserved, not recreated from scratch.

## Findings / risks

1. **Two admin entry points create a split-workspace experience.** `/admin` is called Public Website Dashboard and `/admin/business-os` is a separate Business OS. Each page contains its own sign-in UI and module navigation. They use the same Supabase project but should be checked for consistent session persistence, role checks, logout and recovery behavior before unifying.
2. **The Business OS links back to the separate website dashboard.** This confirms the perceived duplication is architectural/navigation duplication, not evidence of two separate business databases.
3. **Astro static build and Lovable's default project model are not a drop-in replacement.** A Lovable-generated app is typically a Vite/React application. Replacing Astro with it would require a deliberate route/content migration and SEO parity work.
4. **GitHub connection is not an import path for this existing repository.** Lovable's documented GitHub workflow creates/links a repository from a Lovable project; do not authorize it to overwrite or replace the existing production repository. For a safe experiment, build a separate Lovable project and a separate prototype repository/branch, then review code and integration manually.
5. **Existing Supabase data is the system of record.** Keep the current Supabase project, table schema, Storage bucket, Auth users, RLS policies and Edge Functions. Never select Lovable Cloud/new Supabase as a replacement backend during this prototype.
6. **Secrets and security:** public publishable key may be used in browser; service-role key and provider API keys must remain server-side. Verify every admin data query is protected by RLS and server-side authorization, not only hidden UI.
7. **SEO migration risk:** retain all current public URL paths, titles/descriptions, canonicals, robots rules, structured data, image alt text, sitemap and redirects. Do not switch DNS or canonical host during prototyping.
8. **Performance risk:** a React SPA shell can add JavaScript and delay content rendering compared with static Astro HTML. Benchmark real mobile Lighthouse/PageSpeed and Core Web Vitals before considering a migration.
9. **Functional risk:** the visual prototype below uses mock data and no writes. It must not be mistaken for a live booking, availability, analytics or AI integration.

## Recommended target architecture

- Keep `materunihosts.com` and current Astro public pages as production source of truth while prototyping.
- Design one central Business OS shell with a single navigation tree. Put Website Management, Experiences, Media and SEO inside it as modules; keep old routes as compatibility routes until every module is migrated and tested.
- Reuse the existing Supabase project and existing tables/API contracts. No schema changes for the first prototype.
- Build a Lovable proof-of-concept in a separate project/repository only. Do not connect production credentials; use mock data or a dedicated staging Supabase project with synthetic records.
- Integrate in small increments after comparing code and testing, not by replacing the entire site.
- Preserve the existing brand system: #1A3322 forest, #FAF7F2 ivory, #E6DFD3 sand, #C5A059 muted gold accent only, #242421 charcoal; Cormorant Garamond headings and Manrope UI/body; authentic Materuni photography only.

## Acceptance gates before any production change

- [ ] Prototype is reviewed on phone and desktop.
- [ ] Auth/session/recovery/logout and admin authorization pass tests.
- [ ] RLS is verified for every table and storage path used.
- [ ] Booking request, approval, availability and guest notification flows pass end-to-end tests using staging records.
- [ ] Existing production data and media are unchanged.
- [ ] All public URLs and SEO metadata are preserved; redirect map is tested.
- [ ] Structured data validates; sitemap/robots/canonicals are correct.
- [ ] Mobile Lighthouse and field Core Web Vitals are no worse than baseline.
- [ ] Backup and rollback plan is rehearsed.
- [ ] Explicit approval is obtained before merging or deploying.

## What has actually been changed

Only this branch has been created and these prototype/audit files are being added. No production files, backend resources or deployment settings are changed.
