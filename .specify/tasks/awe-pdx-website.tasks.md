# Tasks: Afro-World Entertainment PDX Website (v1)

These tasks implement the AWE_PDX website according to:
- Constitution
- AWE_PDX Website Spec
- AWE_PDX Technical Plan

---

# 1. Setup & Project Structure

- [ ] Verify the repo structure matches the plan.
- [ ] Ensure `afro-world-pdx` contains a working Next.js app.
- [ ] Run `npm install` inside `afro-world-pdx`.
- [ ] Run `npm run dev` and confirm development server runs without errors.
- [ ] Confirm `.specify/specs`, `.specify/plans`, `.specify/tasks` exist.

---

# 2. Global Layout & Styles

### 2.1 Layout
- [ ] Edit `app/layout.tsx`:
  - [ ] Import `<Navbar />` and `<Footer />`.
  - [ ] Wrap site with `.site-container` and `.main-content`.

### 2.2 Global Styles
- [ ] Configure `app/globals.css`:
  - [ ] Define color variables (`--color-bg`, `--color-primary`, etc.).
  - [ ] Set base typography.
  - [ ] Add layout classes.
  - [ ] Style nav and links consistently.

---

# 3. Build Shared UI Components

### 3.1 Navbar
- [ ] Create `components/Navbar.tsx`.
- [ ] Implement all navigation links.
- [ ] Add active link highlighting with `usePathname`.

### 3.2 Footer
- [ ] Create `components/Footer.tsx`.
- [ ] Add © year, organization name, location, tagline.

### 3.3 Hero
- [ ] Create `components/Hero.tsx`.
- [ ] Accept props: title, subtitle, ctaLabel?, ctaHref?.
- [ ] Render CTA button when provided.

### 3.4 Section
- [ ] Create `components/Section.tsx`.
- [ ] Render `<h2>` followed by children.

### 3.5 CTAButton
- [ ] Create `components/CTAButton.tsx`.
- [ ] Pill-style button using primary color.

### 3.6 StatBlock
- [ ] Create `components/StatBlock.tsx`.
- [ ] Card layout with `value` and `label`.

---

# 4. Build Page Templates

### 4.1 Home (`/`)
- [ ] Implement Hero with mission + CTA to Donate.
- [ ] Add mission summary section.
- [ ] Add “What We Do” section.
- [ ] Add Impact section (static data).
- [ ] Add support section (Donate/Sponsors/Contact).

### 4.2 About (`/about`)
- [ ] Add Hero.
- [ ] Add Story, Vision, Mission sections.
- [ ] Add Founder/Leadership bio.

### 4.3 Programs (`/programs`)
- [ ] Add Hero.
- [ ] Add Cultural Programs section.
- [ ] Add Program types bullets.
- [ ] Add Event Services list.
- [ ] Add Who We Serve.
- [ ] Add Future Initiatives.

### 4.4 Events (`/events`)
- [ ] Add Hero.
- [ ] Add Event Approach.
- [ ] Add Event Types.
- [ ] Add Upcoming Events (placeholder).
- [ ] Add Host an Event (CTA to Contact).
- [ ] Add Past Events (placeholder).

### 4.5 Donate (`/donate`)
- [ ] Add Hero.
- [ ] Add Why Support Matters.
- [ ] Add Impact of Giving.
- [ ] Add Donation Levels.
- [ ] Add Ways to Give.
- [ ] Add CTA (external link or mailto for v1).

### 4.6 Sponsors (`/sponsors`)
- [ ] Add Hero.
- [ ] Add Why Sponsor section.
- [ ] Add Sponsorship tiers (Bronze → Diamond).
- [ ] Add in-kind support section.
- [ ] Add CTA linking to Contact.

### 4.7 Contact (`/contact`)
- [ ] Add Hero.
- [ ] Add Get in Touch.
- [ ] Add Booking Instructions.
- [ ] Add Sponsor/Partner notes.
- [ ] Add Stay Connected.

---

# 5. Accessibility & QA

- [ ] All pages:
  - [ ] Exactly one `<h1>` (from Hero).
  - [ ] Section headers use `<h2>`.
- [ ] All buttons/links:
  - [ ] Keyboard navigable.
  - [ ] Visible focus states.
- [ ] Contrast:
  - [ ] Check primary/accent colors meet WCAG standards.
- [ ] Testing:
  - [ ] Check mobile, tablet, and desktop views.
  - [ ] Verify all links and navigation paths.

---

# 6. Documentation & Commit Flow

- [ ] Update `README.md` with:
  - [ ] Project purpose
  - [ ] How to run the Next.js app
  - [ ] Link to `.specify/specs` and `.specify/plans`
- [ ] Commit:
  - [ ] Plan
  - [ ] Tasks
  - [ ] All Next.js implementation work
- [ ] Tag v1 milestone when tasks complete.

