# Technical Plan: Afro-World Entertainment PDX Website (v1)

> This plan explains *how* to implement the AWE_PDX website described in
> `awe-pdx-website.spec.md`, using the constraints from `constitution.md`.

---

## 1. Architecture Overview

- **Framework:** Next.js (App Router)
- **Language:** TypeScript + React
- **Rendering:** Primarily static/SSR pages—no database or dynamic API required in v1.
- **Project Layout:**
  - Root of repo contains `.specify`, documentation, and the Next.js app folder.
  - Next.js application lives inside `afro-world-pdx/`.
  - Pages live under the `/app` directory.
  - Shared UI components live in `/components`.
- **Styling:**  
  - Global styles using CSS variables in `app/globals.css`.
  - Simple inline styles allowed for small layout blocks.
  - No CSS framework (like Tailwind) unless added in a future spec.
- **Routing:** File-based routing with the following required routes:
  - `/`
  - `/about`
  - `/programs`
  - `/events`
  - `/donate`
  - `/sponsors`
  - `/contact`
- **Static assets:** Lives in `public/` (logo, images, icons).

---

## 2. Folder & File Structure

```text
AWE_PDX/
  .specify/
    memory/
      constitution.md
    specs/
      awe-pdx-website.spec.md
    plans/
      awe-pdx-website.plan.md
    tasks/
      awe-pdx-website.tasks.md
    templates/
      (unchanged)
  afro-world-pdx/
    app/
      layout.tsx
      globals.css
      page.tsx
      about/page.tsx
      programs/page.tsx
      events/page.tsx
      donate/page.tsx
      sponsors/page.tsx
      contact/page.tsx
    components/
      Navbar.tsx
      Footer.tsx
      Hero.tsx
      Section.tsx
      CTAButton.tsx
      StatBlock.tsx
    public/
      favicon.ico
    package.json
    next.config.mjs or next.config.ts
    tsconfig.json
