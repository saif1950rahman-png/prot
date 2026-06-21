# Saif Rahman — Personal Brand Portfolio

Dark luxury SaaS-style portfolio built with Next.js 16, TypeScript, Tailwind CSS v4,
and Framer Motion, per the master prompt brief.

## Run it locally

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Build for production

```bash
npm run build
npm run start
```

## Deploy

Push this folder to a GitHub repo, then import it on Vercel (or run `vercel` from
this directory if you have the Vercel CLI). No environment variables are needed —
everything is static content.

## Edit content

Almost all copy, stats, services, FAQ, portfolio links, and testimonials live in
one file: `lib/content.ts`. Edit there first before touching component markup.

## Before deploying — set your real domain

`sitemap.ts`, `robots.ts`, and the JSON-LD structured data in `layout.tsx` all use:

```
process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com"
```

Set `NEXT_PUBLIC_SITE_URL` to your real domain in Vercel's project settings
(or a `.env.local` file locally) once you have one.

## What's built

- Full site: Hero with animated 3D-tilted dashboard mockup, mouse-follow ambient
  glow, scroll parallax on the background mesh, trust marquee, About (stats +
  milestones + info cards), Without/With comparison, Services grid, Portfolio
  (swipeable carousel on mobile, grid on desktop, linked to your two live demo
  sites), Process timeline, Tech stack, Testimonials, FAQ accordion, Final CTA,
  Footer.
- Mobile-first responsive layout, hamburger nav, swipeable portfolio carousel
  on mobile, reduced decorative animation on small screens (floating badges /
  spin / heavier blur turned off below 768px), reduced-motion (OS setting)
  respected everywhere.
- Self-hosted fonts (Bricolage Grotesque display / Geist body / Geist Mono
  utility) — no external font requests at runtime.
- Basic SEO: per-page metadata, OpenGraph tags, `sitemap.xml`, `robots.txt`,
  and `ProfessionalService` JSON-LD structured data.
- Basic accessibility: skip-to-content link, visible focus rings, semantic
  headings, `aria-label`s on icon-only buttons.

## What I can't verify from this environment

- **Lighthouse 95+** — there's no headless browser available in my sandbox,
  so I can't run an actual Lighthouse audit. Run `npm run build && npm run start`
  and check it yourself in Chrome DevTools, or after deploying to Vercel use
  PageSpeed Insights. The build is already lean (no heavy image payloads, no
  unused UI libraries, fonts self-hosted, static-generated page).

## What's stubbed — replace before going live

1. **Testimonials** (`lib/content.ts` -> `testimonials`) — the brief said to
   use "provided client feedback," but none was included in the prompt. The
   three testimonials are clearly-labeled placeholders. Swap in real client
   quotes (or tell me the quotes and I'll drop them in).
2. **Contact email** — `hello@saifrahman.dev` is a placeholder in `FinalCTA.tsx`
   and `Footer.tsx`. Replace with your real email or a form endpoint.
3. **Social links** — Footer GitHub/LinkedIn icons point to `#`. Add your real
   URLs.
4. **Portfolio screenshots** — the two project cards use a styled gradient
   mockup instead of real screenshots (no screenshot tool in my environment).
   Drop real screenshots into `public/` and swap them into
   `components/Portfolio.tsx` for a stronger visual.
5. **Portrait** — the About section uses an initials placeholder ("SR") instead
   of a real photo. Add an image to `public/` and swap it into `components/About.tsx`.
6. **Case study content** — the "Case Study" button on each portfolio card
   expands a short generic paragraph, since no real case-study write-up was
   provided. Replace with real project details/results if you have them.
