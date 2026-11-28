# Oxilah — Enterprise ERP & Custom Software Marketing Site

The marketing website for Oxilah, an enterprise ERP and custom-software development studio. Built with Next.js and a heavily animated, 3D-accented UI to make the pitch — "one platform, every department, total control" — feel as polished as the product it's selling.

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-000000?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-000000?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-000000?style=flat-square&logo=framer&logoColor=0055FF)
[![Live Site](https://img.shields.io/badge/Live_Site-000000?style=flat-square&logo=netlify&logoColor=00C7B7)](https://oxilah.netlify.app)

**Live site:** https://oxilah.netlify.app

## Pages

- **Home** — hero with a `react-three-fiber` 3D scene, services preview, process section, testimonials, final CTA
- **About** — company story, vision & values, milestones timeline, team grid
- **Services** — services grid and detailed breakdown
- **ERP Services** — dedicated ERP pitch: hero (with its own 3D scene), module breakdown, industry use-cases, platform comparison, integrations, spotlight
- **Contact** — contact form wired to a server-side API route that emails the submission via Resend

## Features

- Interactive 3D hero scenes (`@react-three/fiber` + `@react-three/drei` + `three`) on both the Home and ERP Services pages
- Scroll-triggered and staggered entrance animations throughout, built with Framer Motion and GSAP
- A custom cursor, an animated loading screen, and a scroll-progress indicator as global UI chrome (`components/ui/`)
- A working contact form: `POST /api/contact` validates the submission server-side and sends it as a formatted HTML email via the Resend API
- Fully responsive layout with a mobile fallback that skips the 3D scene below a width breakpoint

## Tech stack

Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS · Framer Motion · GSAP · Three.js / React Three Fiber · Resend (transactional email)

## Project structure

```
oxilah/
├── app/
│   ├── page.tsx              # Home
│   ├── about/page.tsx
│   ├── services/page.tsx
│   ├── erp-services/page.tsx
│   ├── contact/page.tsx
│   ├── api/contact/route.ts  # Resend-backed contact form handler
│   └── layout.tsx            # Fonts, navbar/footer, loading screen, cursor, scroll progress
├── components/
│   ├── layout/                # Navbar, Footer
│   ├── sections/              # Page sections (Hero, Modules, Testimonials, 3D scenes, ...)
│   └── ui/                    # Custom cursor, loading screen, scroll progress, logo
├── lib/utils.ts
└── public/images/
```

## Run it locally

```bash
git clone https://github.com/huzaifashamsi05/Oxilah.git
cd Oxilah
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To test the contact form end-to-end, add a `.env.local` with a Resend API key:

```
RESEND_API_KEY=your_resend_api_key
```

Without it, `/api/contact` will still validate the submitted fields but the email send will fail — the sender/recipient addresses in `app/api/contact/route.ts` are placeholders (`onboarding@resend.dev` → `hello@oxilah.com`) meant to be swapped for a verified domain in production.

## Other scripts

```bash
npm run build   # production build
npm run start   # run the production build
npm run lint    # next lint
```

---
More of my work: [github.com/huzaifashamsi05](https://github.com/huzaifashamsi05) · [Portfolio](https://portfolio-showcase-api-server-gilt.vercel.app)
