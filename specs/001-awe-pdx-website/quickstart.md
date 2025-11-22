# Quickstart Guide: AWE_PDX Website Development

**Project**: Afro-World Entertainment PDX Nonprofit Website
**Framework**: Astro + TypeScript + Tailwind CSS
**Target**: 5-week implementation timeline

---

## Prerequisites

Before starting, ensure you have:

- **Node.js**: v18.x or higher ([download](https://nodejs.org/))
- **Git**: Latest version ([download](https://git-scm.com/))
- **Code Editor**: VS Code recommended with extensions:
  - Astro (official)
  - Tailwind CSS IntelliSense
  - ESLint
  - Prettier

**Optional but Recommended:**
- **Stripe Account**: For donation processing (free signup)
- **Cloudflare Account**: For hosting and serverless functions (free tier)
- **Plausible Analytics Account**: For privacy-respecting analytics
- **Resend or SendGrid Account**: For sending contact form emails (free tier)

---

## Week 1: Project Setup & Foundation

### Day 1-2: Initialize Project

```bash
# Create new Astro project
npm create astro@latest awe-pdx-website

# When prompted, choose:
# - Template: Empty
# - TypeScript: Yes (strict)
# - Git: Yes

cd awe-pdx-website

# Install Tailwind CSS
npx astro add tailwind

# Install dependencies for testing
npm install -D vitest @vitest/ui @testing-library/react @testing-library/user-event jest-axe
npm install -D @playwright/test @axe-core/playwright

# Initialize Git repository (if not already done)
git init
git add .
git commit -m "Initial Astro project setup"
```

### Day 3: Configure Project Structure

```bash
# Create directory structure
mkdir -p src/components/{navigation,footer,hero,cta,forms}
mkdir -p src/pages/{about,programs,events,donate,sponsors,contact}
mkdir -p src/styles
mkdir -p src/content/{pages,programs,config}
mkdir -p public/images
mkdir -p tests/{unit,e2e}

# Create configuration files
touch src/content/config.ts
touch tailwind.config.cjs
touch vitest.config.ts
touch playwright.config.ts
```

**Update `tailwind.config.cjs`** with AWE_PDX brand colors:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./src/**/*.{astro,html,js,jsx,md,mdx,svelte,ts,tsx,vue}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#fef2f2',
          100: '#fee2e2',
          500: '#ef4444',  // Customize to AWE_PDX brand
          600: '#dc2626',
          700: '#b91c1c',
        },
        secondary: {
          500: '#3b82f6',  // Customize to AWE_PDX brand
        },
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
        display: ['Montserrat', 'sans-serif'],
      },
    },
  },
  plugins: [],
}
```

**Create `src/content/config.ts`** (Content Collections schema):

```typescript
import { z, defineCollection } from 'astro:content';

const pagesCollection = defineCollection({
  schema: z.object({
    title: z.string().max(60),
    metaDescription: z.string().min(150).max(160),
    canonicalUrl: z.string().url(),
    layout: z.enum(['home', 'standard', 'donate', 'contact']),
    publishedAt: z.date(),
  }),
});

export const collections = {
  pages: pagesCollection,
};
```

### Day 4-5: Build Core Layouts

**Create `src/layouts/BaseLayout.astro`:**

```astro
---
interface Props {
  title: string;
  metaDescription: string;
  canonicalUrl: string;
}

const { title, metaDescription, canonicalUrl } = Astro.props;
---

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{title}</title>
    <meta name="description" content={metaDescription} />
    <link rel="canonical" href={canonicalUrl} />

    <!-- Open Graph / Facebook -->
    <meta property="og:type" content="website" />
    <meta property="og:url" content={canonicalUrl} />
    <meta property="og:title" content={title} />
    <meta property="og:description" content={metaDescription} />

    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Montserrat:wght@700;800&display=swap" rel="stylesheet" />
  </head>
  <body class="font-sans antialiased">
    <a href="#main-content" class="sr-only focus:not-sr-only">Skip to main content</a>

    <!-- Navigation will be imported here -->

    <main id="main-content">
      <slot />
    </main>

    <!-- Footer will be imported here -->
  </body>
</html>
```

---

## Week 2: Global Components

### Day 1-2: Navigation Component

**Create `src/components/navigation/Navbar.astro`:**

```astro
---
const navItems = [
  { label: 'Home', url: '/' },
  { label: 'About', url: '/about' },
  { label: 'Programs', url: '/programs' },
  { label: 'Events', url: '/events' },
  { label: 'Donate', url: '/donate' },
  { label: 'Sponsors', url: '/sponsors' },
  { label: 'Contact', url: '/contact' },
];

const currentPath = Astro.url.pathname;
---

<nav class="bg-white shadow-md" aria-label="Main navigation">
  <div class="container mx-auto px-4 py-4">
    <div class="flex items-center justify-between">
      <!-- Logo -->
      <a href="/" class="text-2xl font-display font-bold text-primary-600">
        AWE PDX
      </a>

      <!-- Desktop Navigation -->
      <ul class="hidden md:flex space-x-8">
        {navItems.map(item => (
          <li>
            <a
              href={item.url}
              class={`text-gray-700 hover:text-primary-600 transition ${
                currentPath === item.url ? 'font-semibold text-primary-600' : ''
              }`}
              aria-current={currentPath === item.url ? 'page' : undefined}
            >
              {item.label}
            </a>
          </li>
        ))}
      </ul>

      <!-- Mobile Menu Button -->
      <button
        class="md:hidden"
        aria-label="Toggle menu"
        aria-expanded="false"
      >
        Menu
      </button>
    </div>
  </div>
</nav>
```

### Day 3: Footer Component

**Create `src/components/footer/Footer.astro`:**

```astro
---
const currentYear = new Date().getFullYear();
---

<footer class="bg-gray-900 text-white py-12">
  <div class="container mx-auto px-4">
    <div class="grid md:grid-cols-3 gap-8">
      <!-- Organization Info -->
      <div>
        <h3 class="text-xl font-display font-bold mb-4">Afro-World Entertainment PDX</h3>
        <p class="text-gray-400">Culture · Community · Creativity</p>
        <p class="text-gray-400 mt-2">Portland, Oregon</p>
      </div>

      <!-- Quick Links -->
      <div>
        <h4 class="font-semibold mb-4">Quick Links</h4>
        <ul class="space-y-2">
          <li><a href="/about" class="text-gray-400 hover:text-white transition">About</a></li>
          <li><a href="/programs" class="text-gray-400 hover:text-white transition">Programs</a></li>
          <li><a href="/donate" class="text-gray-400 hover:text-white transition">Donate</a></li>
          <li><a href="/contact" class="text-gray-400 hover:text-white transition">Contact</a></li>
        </ul>
      </div>

      <!-- Contact -->
      <div>
        <h4 class="font-semibold mb-4">Get in Touch</h4>
        <p class="text-gray-400">Email: <a href="mailto:info@awepdx.org" class="hover:text-white transition">info@awepdx.org</a></p>
      </div>
    </div>

    <div class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400">
      <p>&copy; {currentYear} Afro-World Entertainment PDX. All rights reserved.</p>
    </div>
  </div>
</footer>
```

### Day 4-5: Reusable Components

**Create `src/components/cta/CTAButton.astro`:**

```astro
---
interface Props {
  label: string;
  url: string;
  variant?: 'primary' | 'secondary' | 'outline';
  size?: 'small' | 'medium' | 'large';
}

const { label, url, variant = 'primary', size = 'medium' } = Astro.props;

const variantClasses = {
  primary: 'bg-primary-600 hover:bg-primary-700 text-white',
  secondary: 'bg-secondary-500 hover:bg-secondary-600 text-white',
  outline: 'border-2 border-primary-600 text-primary-600 hover:bg-primary-50',
};

const sizeClasses = {
  small: 'px-4 py-2 text-sm',
  medium: 'px-6 py-3 text-base',
  large: 'px-8 py-4 text-lg',
};
---

<a
  href={url}
  class={`inline-block font-semibold rounded-lg transition ${variantClasses[variant]} ${sizeClasses[size]}`}
>
  {label}
</a>
```

---

## Week 3: Core Pages

### Day 1: Home Page

**Create `src/pages/index.astro`:**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Navbar from '../components/navigation/Navbar.astro';
import Footer from '../components/footer/Footer.astro';
import CTAButton from '../components/cta/CTAButton.astro';
---

<BaseLayout
  title="Afro-World Entertainment PDX | Where African Culture Comes Alive"
  metaDescription="Preserving, promoting, and celebrating Pan-African culture through community-centered events, programs, and cultural initiatives in Portland, Oregon."
  canonicalUrl="https://awepdx.org"
>
  <Navbar />

  <!-- Hero Section -->
  <section class="bg-primary-50 py-20">
    <div class="container mx-auto px-4 text-center">
      <h1 class="text-5xl font-display font-bold text-gray-900 mb-6">
        Where African Culture Comes Alive in Oregon
      </h1>
      <p class="text-xl text-gray-700 mb-8 max-w-3xl mx-auto">
        Preserving, promoting, and celebrating Pan-African culture through events, programs, and community-centered initiatives.
      </p>
      <div class="flex gap-4 justify-center">
        <CTAButton label="Support Our Work" url="/donate" variant="primary" size="large" />
        <CTAButton label="Learn About Our Programs" url="/programs" variant="outline" size="large" />
      </div>
    </div>
  </section>

  <!-- Mission Summary -->
  <section class="py-16">
    <div class="container mx-auto px-4 max-w-4xl">
      <h2 class="text-3xl font-display font-bold text-center mb-6">Our Mission</h2>
      <p class="text-lg text-gray-700 text-center">
        We preserve, promote, and celebrate Pan-African culture through events, programs, and community-centered initiatives that empower artists, educate youth, and build cultural bridges across Oregon.
      </p>
    </div>
  </section>

  <!-- Impact Snapshot -->
  <section class="bg-gray-50 py-16">
    <div class="container mx-auto px-4">
      <h2 class="text-3xl font-display font-bold text-center mb-12">Our Impact</h2>
      <div class="grid md:grid-cols-4 gap-8 text-center">
        <div>
          <p class="text-5xl font-bold text-primary-600 mb-2">5,000+</p>
          <p class="text-gray-700">Community Members Engaged</p>
        </div>
        <div>
          <p class="text-5xl font-bold text-primary-600 mb-2">100+</p>
          <p class="text-gray-700">Artists Supported</p>
        </div>
        <div>
          <p class="text-5xl font-bold text-primary-600 mb-2">25+</p>
          <p class="text-gray-700">Events Per Year</p>
        </div>
        <div>
          <p class="text-5xl font-bold text-primary-600 mb-2">12+</p>
          <p class="text-gray-700">Youth Programs</p>
        </div>
      </div>
    </div>
  </section>

  <Footer />
</BaseLayout>
```

### Day 2: About & Programs Pages

Follow similar structure as Home page, using content from the feature spec.

### Day 3: Donate Page

**Create `src/pages/donate.astro`** with Stripe integration:

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Navbar from '../components/navigation/Navbar.astro';
import Footer from '../components/footer/Footer.astro';
---

<BaseLayout
  title="Donate | Afro-World Entertainment PDX"
  metaDescription="Support Afro-World Entertainment PDX's mission to preserve and celebrate Pan-African culture through youth programs, cultural events, and artist support."
  canonicalUrl="https://awepdx.org/donate"
>
  <Navbar />

  <section class="py-16">
    <div class="container mx-auto px-4 max-w-4xl">
      <h1 class="text-4xl font-display font-bold text-center mb-8">Support Our Work</h1>

      <!-- Donation tiers and Stripe integration go here -->

    </div>
  </section>

  <Footer />
</BaseLayout>
```

### Day 4-5: Contact & Remaining Pages

Build Contact, Sponsors, and Events pages using similar patterns.

---

## Week 4: Testing & Optimization

### Day 1-2: Component Tests

**Create `tests/unit/CTAButton.test.tsx`:**

```typescript
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { axe } from 'jest-axe';

describe('CTAButton', () => {
  it('renders with correct text', () => {
    render(<CTAButton label="Donate Now" url="/donate" />);
    expect(screen.getByText('Donate Now')).toBeInTheDocument();
  });

  it('has no accessibility violations', async () => {
    const { container } = render(<CTAButton label="Donate" url="/donate" />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

### Day 3: E2E Tests

**Create `tests/e2e/donate.spec.ts`:**

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('Donate Page', () => {
  test('should have no accessibility violations', async ({ page }) => {
    await page.goto('/donate');

    const accessibilityScanResults = await new AxeBuilder({ page }).analyze();
    expect(accessibilityScanResults.violations).toEqual([]);
  });

  test('should display donation tiers', async ({ page }) => {
    await page.goto('/donate');
    await expect(page.locator('text=$25')).toBeVisible();
    await expect(page.locator('text=$50')).toBeVisible();
  });
});
```

### Day 4: Performance Optimization

```bash
# Run Lighthouse audit
npm run build
npx serve dist
npx lighthouse http://localhost:3000 --view

# Target scores:
# - Performance: 90+
# - Accessibility: 100
# - Best Practices: 90+
# - SEO: 90+
```

**Optimization checklist:**
- [ ] Images converted to WebP format
- [ ] Images lazy-loaded (except above-the-fold)
- [ ] Fonts preloaded
- [ ] Unused CSS purged
- [ ] JavaScript minified
- [ ] HTTPS enabled

### Day 5: Accessibility Audit

```bash
# Run automated accessibility tests
npm run test:e2e

# Manual testing:
# - Keyboard navigation (Tab, Enter, Esc)
# - Screen reader testing (NVDA, JAWS, VoiceOver)
# - Color contrast check (WAVE tool)
# - Form labels and error messages
```

---

## Week 5: Deployment & Launch

### Day 1: Cloudflare Pages Setup

```bash
# Install Wrangler CLI (Cloudflare's CLI tool)
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Install Astro Cloudflare adapter
npm install @astrojs/cloudflare
```

**Update `astro.config.mjs`:**

```javascript
import { defineConfig } from 'astro/config';
import cloudflare from '@astrojs/cloudflare';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  output: 'static', // or 'hybrid' if using server-side features
  adapter: cloudflare(),
  integrations: [tailwind()],
});
```

**Alternative: Connect via Cloudflare Dashboard (Recommended for GitHub integration)**

1. Go to [Cloudflare Pages](https://dash.cloudflare.com/pages)
2. Click "Create a project"
3. Connect to GitHub
4. Select your repository
5. Configure build settings:
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
   - **Root directory**: `/` (or your monorepo path)
   - **Environment variables**: Add any needed (e.g., `NODE_VERSION=18`)
6. Click "Save and Deploy"

### Day 2: Configure Forms with Cloudflare Worker

**Create Cloudflare Worker for Contact Form** (`functions/api/contact.ts`):

```typescript
export interface Env {
  RESEND_API_KEY: string;
}

export const onRequestPost: PagesFunction<Env> = async (context) => {
  try {
    const formData = await context.request.json();

    // Validate form data
    if (!formData.name || !formData.email || !formData.message) {
      return new Response(JSON.stringify({
        success: false,
        error: 'Missing required fields'
      }), {
        status: 400,
        headers: { 'Content-Type': 'application/json' }
      });
    }

    // Check honeypot
    if (formData.honeypot) {
      return new Response(JSON.stringify({
        success: false,
        error: 'Spam detected'
      }), { status: 400 });
    }

    // Send email via Resend
    const emailResponse = await fetch('https://api.resend.com/emails', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${context.env.RESEND_API_KEY}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        from: 'website@awepdx.org',
        to: 'info@awepdx.org',
        subject: `Contact Form: ${formData.inquiryType}`,
        html: `
          <h2>New Contact Form Submission</h2>
          <p><strong>Name:</strong> ${formData.name}</p>
          <p><strong>Email:</strong> ${formData.email}</p>
          <p><strong>Inquiry Type:</strong> ${formData.inquiryType}</p>
          <p><strong>Message:</strong></p>
          <p>${formData.message}</p>
        `,
      }),
    });

    if (!emailResponse.ok) {
      throw new Error('Failed to send email');
    }

    return new Response(JSON.stringify({
      success: true,
      message: 'Thank you for contacting us!'
    }), {
      status: 200,
      headers: { 'Content-Type': 'application/json' }
    });

  } catch (error) {
    return new Response(JSON.stringify({
      success: false,
      error: 'Server error'
    }), {
      status: 500,
      headers: { 'Content-Type': 'application/json' }
    });
  }
};
```

**Note**: Set `RESEND_API_KEY` as an environment variable in Cloudflare Pages dashboard.

### Day 3: Stripe Integration

```bash
# Install Stripe
npm install stripe @stripe/stripe-js

# Set environment variables
# STRIPE_PUBLISHABLE_KEY=pk_live_...
# STRIPE_SECRET_KEY=sk_live_...
```

### Day 4: Analytics Setup

**Add Plausible Analytics** to `BaseLayout.astro`:

```html
<script defer data-domain="awepdx.org" src="https://plausible.io/js/script.js"></script>
```

### Day 5: Final Checks & Launch

```bash
# Build production version
npm run build

# Test production build locally
npx serve dist

# Deploy to Cloudflare Pages
# Option 1: Via Dashboard (automatic on git push)
git add .
git commit -m "Production ready"
git push origin main

# Option 2: Via Wrangler CLI
wrangler pages publish dist --project-name=awe-pdx-website

# Verify deployment
# - All pages load correctly
# - Forms submit successfully (test contact form)
# - Donations process correctly
# - Analytics tracking works
# - HTTPS enabled (automatic with Cloudflare)
# - Custom domain configured (via Cloudflare dashboard)
```

---

## Post-Launch Checklist

- [ ] All 7 pages deployed and accessible
- [ ] Navigation works on mobile and desktop
- [ ] Contact form submissions received
- [ ] Donation flow tested end-to-end
- [ ] Accessibility audit passed (WCAG 2.1 AA)
- [ ] Performance targets met (<3s page load)
- [ ] SEO meta tags verified
- [ ] Analytics tracking confirmed
- [ ] Custom domain configured
- [ ] SSL certificate active
- [ ] Backup strategy in place

---

## Maintenance & Updates

### Weekly
- [ ] Check form submissions (Resend dashboard or email)
- [ ] Review analytics (traffic, donations)
- [ ] Monitor uptime (Cloudflare Pages dashboard)

### Monthly
- [ ] Update dependency versions (npm update)
- [ ] Review and respond to contact inquiries
- [ ] Update impact metrics (if new data available)

### Quarterly
- [ ] Run accessibility audit
- [ ] Run performance audit
- [ ] Review and update content
- [ ] Backup content and configuration

---

## Resources

### Documentation
- [Astro Docs](https://docs.astro.build/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Stripe Docs](https://stripe.com/docs)
- [Resend Docs](https://resend.com/docs)

### Testing
- [Vitest Docs](https://vitest.dev/)
- [Playwright Docs](https://playwright.dev/)
- [Testing Library Docs](https://testing-library.com/)

### Accessibility
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WAVE Tool](https://wave.webaim.org/)
- [Accessibility Insights](https://accessibilityinsights.io/)

### Design
- [Tailwind UI Components](https://tailwindui.com/)
- [Heroicons](https://heroicons.com/)

---

## Support

For questions or issues during development:
- **Technical**: tech@awepdx.org
- **General**: info@awepdx.org
- **GitHub Issues**: (repository link TBD)

---

**Good luck with the build! 🚀**
