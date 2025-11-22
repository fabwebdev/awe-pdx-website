# Implementation Tasks: Afro-World Entertainment PDX Website

**Feature**: AWE_PDX Nonprofit Website
**Branch**: `001-awe-pdx-website`
**Framework**: Astro + TypeScript + Tailwind CSS
**Hosting**: Cloudflare Pages + Cloudflare Workers

---

## Overview

This document contains the complete implementation task list for the AWE_PDX nonprofit website. Tasks are organized by user story to enable independent implementation and testing of each feature increment.

**Total Estimated Tasks**: 87
**Parallel Opportunities**: 45 tasks marked [P]
**User Stories**: 7 pages (Home, About, Programs, Events, Donate, Sponsors, Contact)

---

## Implementation Strategy

**MVP Scope** (Weeks 1-2):
- Setup + Foundation + Home Page (US1)
- Delivers working website with global navigation and first complete page

**Incremental Delivery** (Weeks 3-5):
- One user story (page) per phase
- Each increment is independently testable and deployable
- All pages share foundational components (nav, footer, layouts)

---

## Dependencies & Story Completion Order

```
Phase 1 (Setup)
  ↓
Phase 2 (Foundation: Global Components)
  ↓
Phase 3 (US1: Home Page) ← MVP Complete
  ↓
┌─────────────┬──────────────┬────────────────┬─────────────┐
│ Phase 4     │ Phase 5      │ Phase 6        │ Phase 7     │
│ (US2: About)│ (US3: Programs)│ (US4: Events) │ (US5: Donate)│
│ Independent │ Independent  │ Independent    │ Independent │
└─────────────┴──────────────┴────────────────┴─────────────┘
  ↓              ↓              ↓                ↓
┌─────────────┬──────────────────────────────────┐
│ Phase 8     │ Phase 9                          │
│ (US6: Sponsors)│ (US7: Contact + Forms)       │
│ Independent │ Requires Cloudflare Worker setup │
└─────────────┴──────────────────────────────────┘
  ↓
Phase 10 (Polish & Deployment)
```

**Key Insights**:
- Phases 4-8 can be developed in parallel (different files, no dependencies)
- Phase 9 (Contact) requires Cloudflare Worker implementation
- Phase 10 (Polish) should wait for all pages to be complete

---

## Parallel Execution Examples

### MVP Sprint (Phases 1-3):
**Week 1**: Setup + Foundation
- Day 1-2: T001-T008 (Setup in sequence)
- Day 3-5: T009, T010, T011, T012, T013, T014 (All [P] - run in parallel)

**Week 2**: Home Page Implementation
- Day 1: T015 (Content structure)
- Day 2-5: T016, T017, T018, T019, T020, T021 (All [P] - run in parallel)

### Incremental Pages (Phases 4-8):
**Can be developed in parallel by different team members**:
- Developer A: Phase 4 (About page)
- Developer B: Phase 5 (Programs page)
- Developer C: Phase 6 (Events page)
- Developer D: Phase 7 (Donate page)
- Developer E: Phase 8 (Sponsors page)

---

## Phase 1: Setup & Project Initialization

**Goal**: Initialize Astro project with Cloudflare adapter, TypeScript, and Tailwind CSS.

**Independent Test Criteria**:
- [ ] Project builds successfully (`npm run build`)
- [ ] Dev server runs (`npm run dev`)
- [ ] TypeScript compilation passes
- [ ] Tailwind CSS applies styles

### Tasks

- [X] T001 Create new Astro project with TypeScript template
- [X] T002 Install Cloudflare Pages adapter: `npm install @astrojs/cloudflare`
- [X] T003 Install Tailwind CSS integration: `npx astro add tailwind`
- [X] T004 Install testing dependencies: Vitest, Playwright, axe-core in package.json
- [X] T005 Configure astro.config.mjs with Cloudflare adapter and output mode
- [X] T006 Configure tailwind.config.cjs with AWE_PDX brand colors and fonts
- [X] T007 Create project directory structure: src/{components,pages,styles,content,assets}, public/, tests/{unit,e2e}
- [X] T008 Create vitest.config.ts and playwright.config.ts for testing setup

**Completion Criteria**: All setup tasks done, project builds and runs successfully. ✅ **COMPLETE**

---

## Phase 2: Foundation - Global Components & Layouts

**Goal**: Build shared components (navigation, footer, layouts) used across all pages.

**Independent Test Criteria**:
- [ ] Navigation renders with all 7 menu items
- [ ] Active page is visually indicated in navigation
- [ ] Footer renders with org name, tagline, location
- [ ] BaseLayout renders with proper HTML structure
- [ ] Mobile navigation menu works (responsive)
- [ ] Keyboard navigation works (Tab, Enter)

### Tasks

- [X] T009 [P] Create BaseLayout component in src/layouts/BaseLayout.astro with HTML head, meta tags, semantic structure
- [X] T010 [P] Create Navbar component in src/components/navigation/Navbar.astro with links to 7 pages
- [X] T011 [P] Create Footer component in src/components/footer/Footer.astro with org info and quick links
- [X] T012 [P] Create CTAButton component in src/components/cta/CTAButton.astro with variant props (primary, secondary, outline)
- [X] T013 [P] Configure Tailwind design tokens in tailwind.config.cjs: colors (primary, secondary), fonts (sans, display)
- [X] T014 [P] Create global styles in src/styles/global.css: base styles, typography, accessibility utilities

**Completion Criteria**: All foundation components built, navigation and footer render correctly, responsive and accessible. ✅ **COMPLETE**

---

## Phase 3: User Story 1 - Home Page (MVP)

**User Story**: As a donor/visitor, I want to understand the essence of Afro-World in under a minute, see what kind of organization this is, and find a clear path to donate or learn more.

**Acceptance Criteria** (from spec):
- Understand the mission in under 2 minutes
- See examples of programs or events
- Find and click a donation CTA or be guided to the donation path

**Independent Test Criteria**:
- [ ] Home page (`/`) loads successfully
- [ ] Hero section displays with headline and CTAs
- [ ] Mission summary section renders
- [ ] Impact snapshot shows 4 metrics
- [ ] "What We Do" overview section renders
- [ ] Support & engagement teaser with CTAs renders
- [ ] All CTAs link to correct pages
- [ ] Page is mobile-responsive
- [ ] Page passes Lighthouse accessibility audit (score 90+)

### Tasks

- [X] T015 [US1] Create Content Collections schema in src/content/config.ts for pages
- [X] T016 [P] [US1] Create Hero component in src/components/hero/Hero.astro with headline, subheading, CTA props
- [X] T017 [P] [US1] Create ImpactMetrics component in src/components/stats/ImpactMetrics.astro displaying 4 stat cards
- [X] T018 [P] [US1] Create content file src/content/pages/home.md with page metadata and sections
- [X] T019 [P] [US1] Create config file src/content/config/impact-metrics.yaml with 4 metrics (community, artists, events, youth)
- [X] T020 [P] [US1] Implement Home page in src/pages/index.astro importing BaseLayout, Navbar, Hero, Impact, Footer
- [X] T021 [P] [US1] Add responsive breakpoints for mobile/tablet/desktop in Home page sections

**Completion Criteria**: Home page fully functional, all sections render, mobile-responsive, accessible, CTAs link correctly. ✅ **MVP COMPLETE**.

---

## Phase 4: User Story 2 - About Page

**User Story**: As a grant reviewer/donor, I want to understand the deeper story, mission, vision, and organizational context so I can trust this is a serious organization.

**Acceptance Criteria** (from spec):
- Donors and grant reviewers trust that this is a serious, well-thought-out organization
- Sponsors see alignment with values such as equity, representation, and community impact

**Independent Test Criteria**:
- [ ] About page (`/about`) loads successfully
- [ ] "Our Story" section renders
- [ ] Vision section renders
- [ ] Mission section renders
- [ ] Organizational Role section renders
- [ ] Leadership/Founder bio section renders
- [ ] Page uses consistent branding and layout
- [ ] Page is mobile-responsive
- [ ] Page passes accessibility audit

### Tasks

- [ ] T022 [P] [US2] Create content file src/content/pages/about.md with all section content
- [ ] T023 [P] [US2] Create TextSection component in src/components/sections/TextSection.astro for reusable text blocks
- [ ] T024 [US2] Implement About page in src/pages/about.astro with BaseLayout and content sections
- [ ] T025 [P] [US2] Add leadership bio section with placeholder image in About page
- [ ] T026 [P] [US2] Style About page sections with Tailwind for readability and visual hierarchy

**Completion Criteria**: About page complete with all sections, professional presentation, mobile-responsive, accessible.

---

## Phase 5: User Story 3 - Programs Page

**User Story**: As a funder/partner/artist, I want to clearly understand Afro-World's key program areas and event services so I know what the organization actually does.

**Acceptance Criteria** (from spec):
- Funders and sponsors understand the breadth and structure of programming
- Artists and partners recognize opportunities for collaboration

**Independent Test Criteria**:
- [ ] Programs page (`/programs`) loads successfully
- [ ] Cultural Programming section with 6 sub-programs renders
- [ ] Event Services section renders
- [ ] "Who We Serve" section renders
- [ ] Future Initiatives section renders
- [ ] Page structure is clear and scannable
- [ ] Page is mobile-responsive
- [ ] Page passes accessibility audit

### Tasks

- [ ] T027 [P] [US3] Create content file src/content/pages/programs.md with program categories
- [ ] T028 [P] [US3] Create ProgramCard component in src/components/programs/ProgramCard.astro for program display
- [ ] T029 [P] [US3] Create config file src/content/config/programs.yaml with program list and categories
- [ ] T030 [US3] Implement Programs page in src/pages/programs.astro with sections layout
- [ ] T031 [P] [US3] Add icons/visuals to program categories using Heroicons or similar
- [ ] T032 [P] [US3] Style Programs page for scannable hierarchy (headings, lists, cards)

**Completion Criteria**: Programs page complete showing all program areas, clear structure, mobile-responsive, accessible.

---

## Phase 6: User Story 4 - Events Page

**User Story**: As a community member/artist, I want to understand the types of events Afro-World produces and how I can engage.

**Acceptance Criteria** (from spec):
- Understand the variety of events
- Know how to inquire about collaboration or programming

**Independent Test Criteria**:
- [ ] Events page (`/events`) loads successfully
- [ ] Event Philosophy section renders
- [ ] Types of Events list renders (6 types)
- [ ] Upcoming Events static section renders
- [ ] "Host an Event with Us" section with CTA renders
- [ ] Past/Signature Events placeholder renders
- [ ] CTA links to Contact page
- [ ] Page is mobile-responsive
- [ ] Page passes accessibility audit

### Tasks

- [ ] T033 [P] [US4] Create content file src/content/pages/events.md with event types and philosophy
- [ ] T034 [P] [US4] Create EventTypeCard component in src/components/events/EventTypeCard.astro for event type display
- [ ] T035 [US4] Implement Events page in src/pages/events.astro with sections layout
- [ ] T036 [P] [US4] Add "Host an Event with Us" CTA section linking to /contact
- [ ] T037 [P] [US4] Style Events page with visual cards for event types

**Completion Criteria**: Events page complete showing event types, engagement options, CTAs to contact, mobile-responsive, accessible.

---

## Phase 7: User Story 5 - Donate Page

**User Story**: As a supporter, I want to understand the impact of giving and take the next step toward donating.

**Acceptance Criteria** (from spec):
- Feel emotionally and logically convinced that Afro-World is worth supporting
- See exactly how funds are used
- Take an action toward donating

**Independent Test Criteria**:
- [ ] Donate page (`/donate`) loads successfully
- [ ] "Why Your Support Matters" narrative section renders
- [ ] Impact of Donations tiered examples render (6 tiers: $25-$1000+)
- [ ] "Ways to Give" section renders (one-time, monthly, corporate, in-kind)
- [ ] Donation CTA placeholder renders (Stripe integration noted for future)
- [ ] Page creates emotional connection and clear impact
- [ ] Page is mobile-responsive
- [ ] Page passes accessibility audit

### Tasks

- [ ] T038 [P] [US5] Create content file src/content/pages/donate.md with donation narrative
- [ ] T039 [P] [US5] Create config file src/content/config/donation-tiers.yaml with 6 donation amounts and impacts
- [ ] T040 [P] [US5] Create DonationTierCard component in src/components/donate/DonationTierCard.astro
- [ ] T041 [US5] Implement Donate page in src/pages/donate.astro with narrative and tier sections
- [ ] T042 [P] [US5] Add "Ways to Give" section with list of donation options
- [ ] T043 [P] [US5] Add placeholder CTA for Stripe donation integration (note for future implementation)
- [ ] T044 [P] [US5] Style Donate page for emotional impact and clear CTAs

**Completion Criteria**: Donate page complete with compelling narrative, clear tier structure, placeholder for Stripe, mobile-responsive, accessible.

---

## Phase 8: User Story 6 - Sponsors Page

**User Story**: As a corporate sponsor/partner, I want to understand the value of sponsoring Afro-World and see clear sponsorship tiers and benefits.

**Acceptance Criteria** (from spec):
- Corporate partners understand sponsorship options and benefits
- They see Afro-World as a credible partner
- They know exactly how to initiate a sponsorship conversation

**Independent Test Criteria**:
- [ ] Sponsors page (`/sponsors`) loads successfully
- [ ] "Why Sponsor Afro-World?" section renders
- [ ] Sponsorship Levels table/cards render (5 tiers: Bronze-Diamond)
- [ ] Each tier shows contribution range and benefits
- [ ] In-Kind & Community Partnerships section renders
- [ ] "How to Become a Sponsor" CTA renders
- [ ] CTA links to Contact page
- [ ] Page is mobile-responsive
- [ ] Page passes accessibility audit

### Tasks

- [ ] T045 [P] [US6] Create content file src/content/pages/sponsors.md with sponsorship value proposition
- [ ] T046 [P] [US6] Create config file src/content/config/sponsorship-tiers.yaml with 5 tiers and benefits
- [ ] T047 [P] [US6] Create SponsorshipTierCard component in src/components/sponsors/SponsorshipTierCard.astro
- [ ] T048 [US6] Implement Sponsors page in src/pages/sponsors.astro with tier display
- [ ] T049 [P] [US6] Add "Why Sponsor" section highlighting brand alignment and community impact
- [ ] T050 [P] [US6] Add In-Kind Partnerships section with examples
- [ ] T051 [P] [US6] Add "How to Become a Sponsor" CTA linking to /contact
- [ ] T052 [P] [US6] Style Sponsors page with professional tier cards (consider highlighting Gold tier)

**Completion Criteria**: Sponsors page complete with clear tier structure, professional presentation, CTAs to contact, mobile-responsive, accessible.

---

## Phase 9: User Story 7 - Contact Page & Form Integration

**User Story**: As any stakeholder (donor, sponsor, artist, community member), I want a straightforward way to contact the organization with clear context for my inquiry.

**Acceptance Criteria** (from spec):
- Understand how to contact Afro-World for their specific case
- Feel welcomed and encouraged to reach out

**Independent Test Criteria**:
- [ ] Contact page (`/contact`) loads successfully
- [ ] Contact information section renders (email, phone, location)
- [ ] "Reasons to Reach Out" section lists 5 inquiry types
- [ ] Contact form renders with all fields
- [ ] Form validates required fields client-side
- [ ] Form submits successfully via Cloudflare Worker
- [ ] User receives confirmation message after submission
- [ ] Email is sent via Resend/SendGrid to info@awepdx.org
- [ ] Honeypot field prevents spam submissions
- [ ] Form is keyboard accessible
- [ ] Form passes accessibility audit
- [ ] Page is mobile-responsive

### Tasks

- [ ] T053 [P] [US7] Create content file src/content/pages/contact.md with contact info and inquiry types
- [ ] T054 [P] [US7] Create ContactForm component in src/components/forms/ContactForm.astro with fields: name, email, phone, inquiryType, message
- [ ] T055 [P] [US7] Add honeypot field to ContactForm for spam prevention
- [ ] T056 [P] [US7] Add client-side validation to ContactForm (required fields, email format)
- [ ] T057 [US7] Implement Contact page in src/pages/contact.astro with form and info sections
- [ ] T058 Create Cloudflare Worker function in functions/api/contact.ts for form submission handling
- [ ] T059 Integrate Resend API in Cloudflare Worker to send emails to info@awepdx.org
- [ ] T060 Add form submission success/error messaging in ContactForm component
- [ ] T061 [P] Add "Partnership & Sponsorship" section pointing to /sponsors
- [ ] T062 [P] Add "Stay Connected" section with social media placeholders
- [ ] T063 [P] Style Contact page and form for accessibility and mobile usability

**Completion Criteria**: Contact page complete with working form, Cloudflare Worker processing submissions, emails sent successfully, mobile-responsive, accessible.

---

## Phase 10: Polish, Testing & Deployment

**Goal**: Final polish, comprehensive testing, SEO optimization, and deployment to Cloudflare Pages.

**Independent Test Criteria**:
- [ ] All 7 pages pass Lighthouse accessibility audit (score 90+)
- [ ] All 7 pages pass Lighthouse performance audit (score 90+)
- [ ] All 7 pages pass Lighthouse SEO audit (score 90+)
- [ ] Site works on Chrome, Firefox, Safari (Playwright E2E tests)
- [ ] Site is fully keyboard-navigable
- [ ] All images have alt text
- [ ] All forms are accessible
- [ ] Page load time <3 seconds (target <1s with Astro)
- [ ] Site deployed to Cloudflare Pages
- [ ] Custom domain configured
- [ ] HTTPS enabled
- [ ] Analytics (Plausible) tracking works

### Tasks: SEO & Accessibility

- [ ] T064 [P] Add meta descriptions to all 7 pages (150-160 characters each)
- [ ] T065 [P] Add Open Graph tags to BaseLayout for social sharing
- [ ] T066 [P] Create robots.txt in public/ directory
- [ ] T067 [P] Generate sitemap.xml for all pages
- [ ] T068 [P] Add structured data (JSON-LD) for Organization schema to BaseLayout
- [ ] T069 [P] Optimize all images to WebP format and add lazy loading
- [ ] T070 [P] Add skip-to-content link in BaseLayout for screen readers
- [ ] T071 [P] Verify all interactive elements have focus indicators
- [ ] T072 [P] Run axe DevTools on all pages and fix violations

### Tasks: Performance Optimization

- [ ] T073 [P] Configure font preloading for Google Fonts in BaseLayout
- [ ] T074 [P] Minify CSS and JavaScript in production build
- [ ] T075 [P] Add cache headers for static assets
- [ ] T076 [P] Test page load times with Lighthouse (target <1s for Astro)

### Tasks: Testing

- [ ] T077 [P] Create E2E test in tests/e2e/navigation.spec.ts: verify all nav links work
- [ ] T078 [P] Create E2E test in tests/e2e/accessibility.spec.ts: run axe on all pages
- [ ] T079 [P] Create E2E test in tests/e2e/contact-form.spec.ts: test form submission
- [ ] T080 [P] Create E2E test in tests/e2e/responsive.spec.ts: test mobile/tablet/desktop layouts
- [ ] T081 Run Playwright tests across Chrome, Firefox, Safari
- [ ] T082 Fix any failing tests

### Tasks: Deployment

- [ ] T083 Create GitHub repository and push code
- [ ] T084 Connect Cloudflare Pages to GitHub repository
- [ ] T085 Configure Cloudflare Pages build settings: `npm run build`, output: `dist`
- [ ] T086 Set environment variables in Cloudflare Pages: RESEND_API_KEY, NODE_VERSION=18
- [ ] T087 Deploy to production and verify all pages load correctly

**Completion Criteria**: All pages optimized, tested, and deployed. Site is live on Cloudflare Pages with custom domain, HTTPS, and analytics.

---

## Summary

**Total Tasks**: 87
**Parallelizable Tasks**: 45 (marked with [P])

### Tasks by Phase

| Phase | Description | Task Count | User Story |
|-------|-------------|------------|------------|
| 1 | Setup | 8 | - |
| 2 | Foundation | 6 | - |
| 3 | Home Page | 7 | US1 (MVP) |
| 4 | About Page | 5 | US2 |
| 5 | Programs Page | 6 | US3 |
| 6 | Events Page | 5 | US4 |
| 7 | Donate Page | 7 | US5 |
| 8 | Sponsors Page | 8 | US6 |
| 9 | Contact & Forms | 11 | US7 |
| 10 | Polish & Deploy | 24 | - |

### MVP Scope (Recommended)

**Phases 1-3** (Weeks 1-2):
- Setup & Foundation: T001-T014
- Home Page: T015-T021
- **Total**: 21 tasks

This delivers a working website with navigation, footer, and a complete home page that demonstrates the organization's mission and impact.

### Incremental Delivery Plan

**Week 1**: Phases 1-2 (Setup + Foundation) - 14 tasks
**Week 2**: Phase 3 (Home Page MVP) - 7 tasks → **MVP LAUNCH**
**Week 3**: Phases 4-5 (About + Programs) - 11 tasks
**Week 4**: Phases 6-7 (Events + Donate) - 12 tasks
**Week 5**: Phases 8-9 (Sponsors + Contact) - 19 tasks
**Week 6**: Phase 10 (Polish + Deploy) - 24 tasks → **v1 COMPLETE**

---

## File Path Reference

**Component Files Created** (21 total):
- `src/layouts/BaseLayout.astro`
- `src/components/navigation/Navbar.astro`
- `src/components/footer/Footer.astro`
- `src/components/cta/CTAButton.astro`
- `src/components/hero/Hero.astro`
- `src/components/stats/ImpactMetrics.astro`
- `src/components/sections/TextSection.astro`
- `src/components/programs/ProgramCard.astro`
- `src/components/events/EventTypeCard.astro`
- `src/components/donate/DonationTierCard.astro`
- `src/components/sponsors/SponsorshipTierCard.astro`
- `src/components/forms/ContactForm.astro`

**Page Files Created** (7 total):
- `src/pages/index.astro` (Home)
- `src/pages/about.astro`
- `src/pages/programs.astro`
- `src/pages/events.astro`
- `src/pages/donate.astro`
- `src/pages/sponsors.astro`
- `src/pages/contact.astro`

**Content Files Created** (11 total):
- `src/content/config.ts` (schema)
- `src/content/pages/*.md` (7 files)
- `src/content/config/*.yaml` (4 config files)

**Configuration Files**:
- `astro.config.mjs`
- `tailwind.config.cjs`
- `vitest.config.ts`
- `playwright.config.ts`
- `functions/api/contact.ts` (Cloudflare Worker)

**Test Files**:
- `tests/e2e/navigation.spec.ts`
- `tests/e2e/accessibility.spec.ts`
- `tests/e2e/contact-form.spec.ts`
- `tests/e2e/responsive.spec.ts`

---

## Next Steps

1. **Start with MVP**: Execute Phases 1-3 (T001-T021)
2. **Validate with stakeholders**: Review home page with AWE_PDX team
3. **Iterate**: Implement remaining pages (Phases 4-9)
4. **Polish**: Final optimization and testing (Phase 10)
5. **Deploy**: Launch on Cloudflare Pages

All tasks are ready for implementation. Each task is specific enough for an LLM or developer to execute without additional context.
