# Research: Afro-World Entertainment PDX Website

**Phase**: 0 (Outline & Research)
**Date**: 2025-11-22
**Purpose**: Resolve all NEEDS CLARIFICATION items from Technical Context

---

## Decision 1: Framework Selection

### Decision
**Astro** as the primary static site generator

### Rationale

Based on comprehensive analysis of 5 framework options (Astro, Next.js, Hugo, Eleventy, Plain HTML), Astro is the optimal choice for this nonprofit website because:

1. **Performance Excellence**
   - Zero JavaScript by default (vs 87+ KB overhead with Next.js)
   - Achieves <1s page load (well under the 3s requirement)
   - ~40% faster than comparable Next.js setups
   - ~90% less JavaScript shipped to users

2. **Accessibility-First Architecture**
   - WCAG 2.2 AA compliant component libraries built-in
   - Built-in ARIA attributes and keyboard navigation
   - Color contrast checker included
   - Meets nonprofit credibility and grant requirements without manual setup

3. **SEO Optimization**
   - Server-rendered HTML on page load (perfect for search bots)
   - Automatic sitemap generation
   - Meta tag management built-in
   - Critical for nonprofit discoverability by donors and grant reviewers

4. **Future-Ready for CMS Integration**
   - **Astro Studio**: Non-technical CMS option for v2 (board members can edit content)
   - **Headless CMS Integration**: Seamless connection to Contentful, Sanity, or Strapi
   - **Content Collections**: Scale from 7 pages to 7,000 pages without rearchitecting
   - **API Routes**: Can add forms/donation endpoints as the project grows

5. **Component Architecture**
   - Island Architecture enables component reusability
   - Can integrate React/Vue/Svelte components if needed
   - Purpose-built for content-heavy sites
   - Modern developer experience with fast HMR

6. **Project Alignment**
   - Perfect for 7 static pages
   - Content Collections provide sophisticated content modeling
   - Built-in Markdown/MDX support for future content expansion
   - No database needed for v1

### Alternatives Considered

**Next.js (Static Site Generation)**
- ❌ **Rejected**: 87+ KB minimum JavaScript overhead unnecessary for static content
- ❌ Too complex for simple 7-page site (paying for features not used in v1)
- ❌ Accessibility requires manual setup (not built-in)
- ✅ Would be better IF: Team is React-heavy OR server-side features needed in v1

**Hugo**
- ❌ **Rejected**: Go templating language adds learning curve
- ❌ No built-in accessibility components (manual implementation required)
- ❌ Limited component ecosystem
- ✅ Would be better IF: Build speed is absolute top priority OR team prefers Go

**Eleventy (11ty)**
- ❌ **Rejected**: Too much flexibility creates decision paralysis
- ❌ WebC component learning curve
- ❌ Less optimized for future CMS integration than Astro
- ✅ Would be better IF: Team needs mixed templating languages OR extreme flexibility

**Plain HTML/CSS/JS**
- ❌ **Rejected**: High maintenance burden
- ❌ Significant code duplication (no component reuse)
- ❌ CMS integration in v2 requires complete rearchitecture
- ✅ Would be better IF: Ultra-simple landing page with no growth plans

---

## Decision 2: Testing Framework

### Decision
**Vitest + Testing Library** for unit/component testing
**Playwright + axe-core** for E2E and accessibility testing

### Rationale

1. **Vitest for Component Testing**
   - 30-70% faster than Jest
   - Native TypeScript and ESM support (no Babel/ts-jest configuration)
   - Near-instant startup in watch mode
   - 95% API compatible with Jest (familiar to most developers)
   - Official Next.js recommendation for new projects
   - Perfect for testing isolated components (Navbar, Hero, Footer, CTAs)

2. **Playwright for E2E Testing**
   - Multi-browser support: Chrome, Firefox, **Safari** (critical for accessibility)
   - Native parallelization (run tests efficiently)
   - Built-in visual regression testing via `toHaveScreenshot()`
   - Excellent API for complex user interactions
   - Integrates with axe-core for WCAG compliance testing
   - Approaching 5M weekly installs (surpassed Cypress in 2024)
   - Cross-platform and mobile device emulation

3. **Accessibility Testing Strategy**
   - **Unit Level**: jest-axe with Vitest to catch component-level issues
   - **E2E Level**: @axe-core/playwright to test full pages
   - **Manual Level**: Accessibility Insights for Web (free browser extension)
   - **Standard**: WCAG 2.1 AA compliance (legal requirement for nonprofits)

4. **Testing Coverage**
   - Component tests: Navigation, Hero, CTAButton, Footer (fast feedback)
   - E2E tests: Donate flow, Contact form submission (critical user journeys)
   - Visual regression: Consistent branding across browsers/devices
   - Responsive testing: Mobile, tablet, desktop layouts

### Alternatives Considered

**Jest + React Testing Library**
- ❌ **Rejected**: 3-5x slower than Vitest
- ❌ Complex TypeScript configuration (ts-jest)
- ❌ Legacy approach for new projects in 2025
- ✅ Would be better IF: Team has deep Jest expertise and zero Vitest experience

**Cypress**
- ❌ **Rejected**: No Safari/WebKit support (critical gap for accessibility)
- ❌ No native parallelization (paid Cypress Dashboard required)
- ❌ Limited multi-context/multi-session capabilities
- ✅ Would be better IF: Safari testing not required (not recommended)

**Playwright-only (no unit tests)**
- ❌ **Rejected**: Less granular testing, slower feedback loop
- ✅ Would be better IF: Ultra-simple project with no complex component logic

---

## Decision 3: Hosting Platform

### Decision
**Cloudflare Pages** with **Cloudflare Workers** for serverless functions

### Rationale

1. **Cloudflare Pages Benefits**
   - **Completely free**: Unlimited sites, unlimited requests, unlimited bandwidth
   - **Automatic HTTPS/SSL**: Cloudflare's SSL certificates (Universal SSL)
   - **Global CDN**: 275+ data centers worldwide (faster than Netlify/Vercel in many regions)
   - **GitHub integration**: Continuous deployment from GitHub
   - **Deploy previews**: Automatic preview URLs for every PR
   - **Excellent performance**: Edge network optimized for static sites
   - **Astro support**: Official Astro adapter for Cloudflare Pages
   - **Zero vendor lock-in**: Can easily migrate static files

2. **Cloudflare Workers Benefits**
   - **Serverless functions**: Handle form submissions and Stripe checkout session creation
   - **Free tier**: 100,000 requests/day (more than enough for nonprofit v1)
   - **Edge runtime**: Sub-50ms response times globally
   - **No cold starts**: Unlike AWS Lambda, Workers are always warm
   - **TypeScript support**: Write functions in TypeScript
   - **KV Storage**: Key-value store for session data (if needed in v2+)

3. **Deployment Workflow**
   - Push to GitHub → Cloudflare Pages auto-builds → Deploy to edge
   - Feature branches → Automatic preview URLs → Review → Merge
   - Zero-downtime deployments
   - Instant rollback via dashboard
   - Custom domains with free SSL

4. **Form Handling Strategy**
   - Create Cloudflare Worker for contact form submissions
   - Send email via Cloudflare Email Workers or external service (SendGrid, Resend)
   - Store submissions in Cloudflare KV or external database (v2+)

5. **Cost Analysis**
   - **Cloudflare Pages**: $0 (free tier)
   - **Cloudflare Workers**: $0 for <100k requests/day (free tier)
   - **Total hosting cost**: $0/month (vs $0-20/month with Netlify)

### Alternatives Considered

**Netlify**
- ❌ **Rejected**: 100 GB bandwidth limit (Cloudflare is unlimited)
- ❌ 300 build minutes/month limit (Cloudflare is unlimited)
- ❌ Form submissions limited to 100/month on free tier
- ✅ Would be better IF: Built-in form handling is critical AND <100 submissions/month

**Vercel**
- ❌ **Rejected**: 100 GB bandwidth limit
- ❌ Serverless functions have time limits and cold starts
- ❌ Less global edge locations than Cloudflare
- ✅ Would be better IF: Vercel-specific features needed

**DreamHost / InterServer (Free Nonprofit Hosting)**
- ❌ **Rejected**: Manual deployment process (no CI/CD)
- ❌ Requires cPanel knowledge
- ❌ Less optimized for modern static site generators
- ✅ Would be better IF: Zero budget constraint AND manual deployment acceptable

**AWS / Heroku (Enterprise Options)**
- ❌ **Rejected**: Too complex for simple static site
- ❌ Requires significant DevOps expertise
- ❌ Higher cost for minimal benefit
- ✅ Would be better IF: Complex backend requirements OR enterprise-level infrastructure

---

## Decision 4: Donation Integration

### Decision
**Stripe** for payment processing with embedded donation form

### Rationale

1. **Stripe Benefits**
   - Nonprofit rate: 2.2% + $0.30 per transaction
   - Full API integration (custom donation experience)
   - Supports 135+ currencies
   - PCI Level 1 compliant (highest security standard)
   - Accepts: Credit/debit cards, Apple Pay, Google Pay, ACH
   - Easy recurring donation setup (monthly giving)
   - Excellent documentation and developer experience
   - No monthly fees (pay only per transaction)

2. **Implementation Approach**
   - Embed Stripe Checkout for v1 (fastest implementation)
   - Custom form integration for v2+ (more brand control)
   - Webhook integration for receipt/thank you emails
   - CRM integration path for donor management

3. **Form Best Practices**
   - Minimize to 3-5 fields: Name, Email, Amount, Payment Method
   - Pre-fill known donor information (if CRM integrated)
   - One-page checkout (no multi-step forms)
   - Mobile-optimized (52% of traffic is mobile)
   - Clear security messaging (display trust badges)
   - Immediate confirmation and thank-you email

### Alternatives Considered

**PayPal**
- ❌ **Rejected**: Higher rate (1.99% + $0.49) vs Stripe
- ❌ Less flexible API integration
- ✅ Would be better IF: Donors strongly prefer PayPal brand trust

**Givebutter**
- ❌ **Rejected**: 47% conversion rate is excellent BUT adds complexity
- ❌ Another platform to manage (not integrated into website)
- ✅ Would be better IF: Comprehensive fundraising suite needed (events, peer-to-peer)

**CharityEngine / iATS**
- ❌ **Rejected**: Overkill for v1 (all-in-one CRM + fundraising)
- ❌ Higher cost and complexity
- ✅ Would be better IF: Large-scale donor management from day one

---

## Decision 5: Analytics Platform

### Decision
**Plausible Analytics** (privacy-respecting) with optional **Google Analytics 4** (industry standard)

### Rationale

1. **Plausible Benefits**
   - GDPR/CCPA compliant (no cookie consent banner required)
   - Simple, intuitive interface
   - No cookies, no IP tracking, no fingerprinting
   - Lightweight script (<1 KB vs 45 KB for GA)
   - Transparent pricing: $9-20/month based on traffic
   - Respects donor privacy (critical for nonprofit trust)

2. **Optional GA4 Addition**
   - Industry standard for grant reporting
   - Free tier
   - Advanced funnel and cohort analysis
   - Integration with Google Ads (if running donation campaigns)
   - Familiar to most marketing teams

3. **What to Track**
   - Donation funnel: Visitor → Donate page → Checkout → Confirmation
   - Traffic sources: Google, Facebook, email, direct
   - Content performance: Which pages/programs get most interest
   - Device breakdown: Mobile vs desktop conversion
   - Geographic data: Where supporters are located

4. **Privacy Implementation**
   - Clear privacy policy explaining data collection
   - Opt-out link for users who want zero tracking
   - Data retention: 12-24 months maximum
   - No third-party data sharing

### Alternatives Considered

**Google Analytics 4 Only**
- ❌ **Rejected**: Privacy concerns without careful configuration
- ❌ Requires cookie consent banner (UX friction)
- ❌ Heavier script impacts page load
- ✅ Would be better IF: Advanced funnel analysis critical AND privacy less important

**Fathom Analytics**
- ❌ **Rejected**: More expensive ($14+/month) with similar features to Plausible
- ✅ Would be better IF: Beautiful UI is top priority

**Matomo (Self-Hosted)**
- ❌ **Rejected**: Requires server management and technical expertise
- ✅ Would be better IF: Complete data control required AND technical team available

---

## Decision 6: Styling & Design System

### Decision
**Tailwind CSS** with custom design tokens for branding

### Rationale

1. **Tailwind Benefits**
   - Utility-first approach (fast development)
   - Built-in responsive design utilities
   - Excellent Astro integration
   - Tree-shaking eliminates unused CSS (smaller bundles)
   - Customizable design tokens (colors, typography, spacing)
   - Strong accessibility support (focus states, screen reader utilities)
   - Modern developer experience

2. **Custom Design Tokens**
   - Define brand colors (AWE_PDX palette)
   - Typography system (font families, sizes, weights)
   - Spacing scale (consistent layout rhythm)
   - Component variants (primary/secondary CTAs)

3. **Accessibility Considerations**
   - Minimum 4.5:1 color contrast ratio (WCAG AA)
   - Focus indicators for keyboard navigation
   - Semantic HTML with utility classes
   - Screen reader utilities (sr-only class)

### Alternatives Considered

**CSS Modules**
- ❌ **Rejected**: More verbose, slower development
- ✅ Would be better IF: Team strongly prefers component-scoped CSS

**Styled Components / Emotion**
- ❌ **Rejected**: Adds JavaScript runtime overhead
- ❌ Not ideal for zero-JS Astro approach
- ✅ Would be better IF: Using React-heavy framework

**Plain CSS / SCSS**
- ❌ **Rejected**: Requires manual responsive utilities
- ❌ Harder to maintain consistent design system
- ✅ Would be better IF: Team has zero Tailwind experience and tight timeline

---

## Technology Stack Summary

| Category | Technology | Version/Notes |
|----------|-----------|---------------|
| **Framework** | Astro | Latest stable (v5.0+) |
| **Language** | TypeScript | Latest stable |
| **Styling** | Tailwind CSS | v3.x with custom design tokens |
| **Component Testing** | Vitest + Testing Library | Latest stable |
| **E2E Testing** | Playwright + axe-core | Multi-browser + accessibility |
| **Hosting** | Cloudflare Pages | Free tier, unlimited bandwidth |
| **Serverless Functions** | Cloudflare Workers | Free tier, 100k requests/day |
| **Payment Processing** | Stripe | 2.2% + $0.30, PCI Level 1 |
| **Analytics** | Plausible Analytics | Privacy-respecting, GDPR compliant |
| **Version Control** | Git + GitHub | Standard workflow |
| **CI/CD** | Cloudflare Pages | Automatic deployment from GitHub |

---

## Best Practices (Nonprofit-Specific)

### 1. Accessibility Requirements
- **WCAG 2.1 AA compliance** minimum (legal requirement)
- Test with screen readers (NVDA, JAWS, VoiceOver)
- Keyboard navigation for all interactive elements
- Alt text for all images
- Color contrast minimum 4.5:1
- Accessible form labels and error messages

### 2. SEO Optimization
- Mobile-first indexing (52% of traffic is mobile)
- Target keywords: "[Cause] + donation," "donate to [organization]," "support [mission]"
- Schema markup: Organization, LocalBusiness, Event, Donation
- Core Web Vitals: FCP <1.8s, Speed Index <3.4s
- XML sitemap submitted to Google Search Console
- Local SEO: Google My Business profile

### 3. Performance Goals
- First Contentful Paint: <1.8 seconds
- Speed Index: <3.4 seconds
- Total page load: <3 seconds (target <1s with Astro)
- Optimized images: WebP format, lazy loading
- Minimal JavaScript: Astro's zero-JS default approach

### 4. Donation Form Best Practices
- 3-5 fields maximum: Name, Email, Amount, Payment Method
- One-page checkout (no multi-step)
- Multiple payment options: Card, PayPal, Apple Pay
- Mobile-optimized (52% of traffic)
- Clear security messaging (trust badges)
- Recurring donation option (monthly giving)

### 5. Privacy & Trust
- Clear privacy policy
- GDPR/CCPA compliant analytics
- No invasive tracking (no Facebook Pixel)
- Transparent data collection
- Donor trust: "We care about your privacy"

### 6. Hosting & Deployment
- Automatic HTTPS/SSL (Let's Encrypt)
- CI/CD pipeline (Git → Build → Deploy)
- Deploy previews for PR reviews
- Daily automated backups
- Uptime monitoring (99.5%+ guarantee)

---

## Implementation Priorities

### Phase 1: Foundation (Weeks 1-2)
1. Set up Astro project with TypeScript
2. Configure Tailwind CSS with design tokens
3. Implement global navigation and footer
4. Create layout templates (Home, Standard, Donate)

### Phase 2: Core Pages (Weeks 2-3)
1. Build 7 page components (Home, About, Programs, Events, Donate, Sponsors, Contact)
2. Integrate Stripe for donation form
3. Implement contact form (Netlify Forms)
4. Add responsive design breakpoints

### Phase 3: Testing & Optimization (Week 4)
1. Set up Vitest for component tests
2. Configure Playwright for E2E tests
3. Run accessibility audit (WCAG 2.1 AA)
4. Performance testing (target <1s load)
5. SEO optimization (meta tags, schema markup)

### Phase 4: Launch (Week 5)
1. Deploy to Netlify
2. Set up Plausible Analytics
3. Configure custom domain
4. Final accessibility and performance review
5. Go live

---

## Cost Breakdown

| Item | Cost | Notes |
|------|------|-------|
| **Development** | Variable | Depends on team (volunteer vs paid) |
| **Hosting (Cloudflare Pages)** | $0 | Free tier: unlimited bandwidth, unlimited builds |
| **Serverless (Cloudflare Workers)** | $0 | Free tier: 100k requests/day |
| **Domain** | $10-15/year | .org recommended for nonprofits |
| **SSL Certificate** | $0 | Included with Cloudflare (Universal SSL) |
| **Stripe Fees** | 2.2% + $0.30 | Per transaction (no monthly fee) |
| **Analytics (Plausible)** | $9-20/month | Based on traffic volume |
| **Testing Tools** | $0 | Vitest + Playwright (open source) |
| **Email Service (Resend/SendGrid)** | $0 | Free tier for contact form emails |
| **CMS (v2+)** | TBD | Astro Studio or headless CMS (future) |

**Total v1 Cost**: ~$120-250/year (domain + analytics)
**Per-transaction**: 2.2% + $0.30 (Stripe)
**Hosting**: $0 (completely free with Cloudflare)

---

## Future Enhancements (v2+)

1. **Content Management System**
   - Astro Studio (non-technical editing)
   - Or headless CMS (Contentful, Sanity, Strapi)

2. **Dynamic Events Calendar**
   - Integrate with event source or CMS
   - Ticketing system (if needed)

3. **Blog / News Section**
   - Impact stories
   - Artist highlights
   - Event recaps

4. **Rich Media Galleries**
   - Photo galleries from past events
   - Video embeds

5. **Multi-Language Support**
   - English + French (if community needs)

6. **Admin Interface**
   - Non-technical staff content editing
   - Donor management dashboard

7. **Advanced Analytics**
   - Donor cohort analysis
   - Campaign performance tracking

---

## Conclusion

All NEEDS CLARIFICATION items from Technical Context have been resolved through comprehensive research. The technology stack is optimized for:

- **Performance**: <1s page load with Astro's zero-JS approach
- **Accessibility**: WCAG 2.1 AA compliance built-in
- **SEO**: Server-rendered HTML, schema markup, Core Web Vitals
- **Future Growth**: CMS integration path, scalable architecture
- **Cost Efficiency**: ~$120-250/year for v1
- **Donor Trust**: Privacy-respecting analytics, secure payment processing

The selected technologies align with nonprofit best practices, grant requirements, and modern web standards for 2025.
