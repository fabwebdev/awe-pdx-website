# Data Model: Afro-World Entertainment PDX Website

**Phase**: 1 (Design & Contracts)
**Date**: 2025-11-22
**Purpose**: Define content entities and structure for the v1 static website

---

## Overview

This document defines the content entities for the AWE_PDX nonprofit website. Since v1 is a static site with no database, these entities represent content structure that will be:
- Hard-coded in Astro components for v1
- Managed via Astro Content Collections (Markdown/MDX files)
- Future-ready for CMS migration in v2+

---

## Core Content Entities

### 1. Page

Represents the 7 main pages of the website.

**Fields:**
- `slug` (string, required): URL-friendly identifier (e.g., "about", "programs")
- `title` (string, required): Page title (e.g., "About Afro-World Entertainment PDX")
- `metaDescription` (string, required): SEO meta description (150-160 characters)
- `metaKeywords` (array of strings, optional): SEO keywords
- `canonicalUrl` (string, required): Full canonical URL for SEO
- `ogImage` (string, optional): Open Graph image for social sharing
- `layout` (enum: "home" | "standard" | "donate" | "contact", required): Template layout
- `publishedAt` (datetime, required): Publication date
- `updatedAt` (datetime, optional): Last update date
- `status` (enum: "draft" | "published", required): Publication status

**Relationships:**
- Has many `ContentSection`

**Validation Rules:**
- `slug` must be unique
- `metaDescription` must be 150-160 characters
- `title` must be 30-60 characters for SEO
- `canonicalUrl` must be valid URL format

**Example:**
```yaml
slug: "about"
title: "About Afro-World Entertainment PDX"
metaDescription: "Learn about our mission to preserve, promote, and celebrate Pan-African culture through community-centered events, programs, and cultural initiatives."
metaKeywords: ["nonprofit", "Portland", "African culture", "community"]
canonicalUrl: "https://awepdx.org/about"
ogImage: "/images/about-og.jpg"
layout: "standard"
publishedAt: "2025-11-22"
status: "published"
```

---

### 2. ContentSection

Represents a section of content within a page (e.g., Hero, Mission Summary, Impact Snapshot).

**Fields:**
- `id` (string, required): Unique section identifier
- `pageSlug` (string, required): Parent page slug (foreign key)
- `sectionType` (enum: "hero" | "text" | "cards" | "stats" | "cta" | "form", required): Component type
- `heading` (string, optional): Section heading
- `subheading` (string, optional): Section subheading
- `body` (markdown, optional): Main content (supports Markdown/MDX)
- `order` (number, required): Display order on page (ascending)
- `backgroundStyle` (enum: "light" | "dark" | "primary" | "accent", optional): Background color

**Relationships:**
- Belongs to `Page`
- Has many `MediaAsset` (images, videos)
- Has many `CallToAction`

**Validation Rules:**
- `order` must be unique per `pageSlug`
- `heading` recommended for accessibility (screen readers)

**Example (Hero Section):**
```yaml
id: "home-hero"
pageSlug: "home"
sectionType: "hero"
heading: "Where African Culture Comes Alive in Oregon"
subheading: "Preserving, promoting, and celebrating Pan-African culture through community-centered events and programs."
order: 1
backgroundStyle: "primary"
```

**Example (Stats Section):**
```yaml
id: "home-impact"
pageSlug: "home"
sectionType: "stats"
heading: "Our Impact"
order: 3
```

---

### 3. CallToAction (CTA)

Represents action buttons/links throughout the site.

**Fields:**
- `id` (string, required): Unique CTA identifier
- `label` (string, required): Button/link text (e.g., "Support Our Work")
- `url` (string, required): Destination URL (internal or external)
- `variant` (enum: "primary" | "secondary" | "outline", required): Visual style
- `size` (enum: "small" | "medium" | "large", optional): Button size
- `icon` (string, optional): Icon name (if using icon library)
- `ariaLabel` (string, optional): Accessible label override
- `sectionId` (string, optional): Parent section (foreign key)

**Relationships:**
- Belongs to `ContentSection` (optional)

**Validation Rules:**
- `label` must be clear action verb (e.g., "Donate", "Learn More", "Contact Us")
- Internal URLs must start with "/" or "#"
- External URLs must be absolute (https://)

**Example:**
```yaml
id: "hero-donate-cta"
label: "Support Our Work"
url: "/donate"
variant: "primary"
size: "large"
sectionId: "home-hero"
```

---

### 4. MediaAsset

Represents images, videos, and other media used throughout the site.

**Fields:**
- `id` (string, required): Unique asset identifier
- `type` (enum: "image" | "video" | "icon", required): Asset type
- `src` (string, required): File path or URL
- `alt` (string, required if image): Accessibility description
- `caption` (string, optional): Display caption
- `width` (number, optional): Original width in pixels
- `height` (number, optional): Original height in pixels
- `fileSize` (number, optional): File size in KB
- `format` (string, optional): File format (e.g., "webp", "jpg", "mp4")
- `sectionId` (string, optional): Parent section (foreign key)

**Relationships:**
- Belongs to `ContentSection` (optional)

**Validation Rules:**
- `alt` required for images (WCAG 2.1 AA compliance)
- `alt` should describe content, not say "image of"
- Recommended formats: WebP for images, MP4 for videos
- Target file size: <500 KB for images, lazy-load large assets

**Example:**
```yaml
id: "hero-image"
type: "image"
src: "/images/hero-background.webp"
alt: "Community members celebrating at an Afro-World cultural festival"
width: 1920
height: 1080
fileSize: 350
format: "webp"
sectionId: "home-hero"
```

---

### 5. NavigationItem

Represents items in the global navigation bar.

**Fields:**
- `id` (string, required): Unique nav item identifier
- `label` (string, required): Display text (e.g., "Programs")
- `url` (string, required): Destination URL
- `order` (number, required): Display order (left to right)
- `isActive` (boolean, computed): True if current page matches URL
- `ariaLabel` (string, optional): Accessible label override
- `isMobileVisible` (boolean, default: true): Show in mobile menu

**Validation Rules:**
- `order` must be unique
- `label` should be concise (1-2 words preferred)

**Example:**
```yaml
id: "nav-programs"
label: "Programs"
url: "/programs"
order: 3
isMobileVisible: true
```

**Full Navigation Set:**
```yaml
- { id: "nav-home", label: "Home", url: "/", order: 1 }
- { id: "nav-about", label: "About", url: "/about", order: 2 }
- { id: "nav-programs", label: "Programs", url: "/programs", order: 3 }
- { id: "nav-events", label: "Events", url: "/events", order: 4 }
- { id: "nav-donate", label: "Donate", url: "/donate", order: 5 }
- { id: "nav-sponsors", label: "Sponsors", url: "/sponsors", order: 6 }
- { id: "nav-contact", label: "Contact", url: "/contact", order: 7 }
```

---

### 6. SponsorshipTier

Represents sponsorship levels on the Sponsors page.

**Fields:**
- `id` (string, required): Unique tier identifier
- `name` (string, required): Tier name (e.g., "Bronze", "Silver", "Gold")
- `contributionMin` (number, required): Minimum contribution amount (USD)
- `contributionMax` (number, optional): Maximum contribution amount (USD)
- `benefits` (array of strings, required): List of benefits (e.g., "Logo on website")
- `order` (number, required): Display order (ascending by contribution)
- `highlighted` (boolean, optional): Visual emphasis (e.g., "Most Popular")

**Validation Rules:**
- `contributionMin` must be positive integer
- `contributionMax` must be greater than `contributionMin` (if set)
- `benefits` must have at least 1 item

**Example:**
```yaml
id: "tier-gold"
name: "Gold"
contributionMin: 5000
contributionMax: 9999
benefits:
  - "Prominent logo placement on website"
  - "Recognition at all events"
  - "Social media shoutouts"
  - "10 complimentary event tickets"
  - "Vendor table at 2 events"
order: 3
highlighted: true
```

**Full Tier Set:**
```yaml
- { id: "tier-bronze", name: "Bronze", contributionMin: 500, contributionMax: 999, order: 1 }
- { id: "tier-silver", name: "Silver", contributionMin: 1000, contributionMax: 2499, order: 2 }
- { id: "tier-gold", name: "Gold", contributionMin: 2500, contributionMax: 4999, order: 3, highlighted: true }
- { id: "tier-platinum", name: "Platinum", contributionMin: 5000, contributionMax: 9999, order: 4 }
- { id: "tier-diamond", name: "Diamond", contributionMin: 10000, order: 5 }
```

---

### 7. ProgramCategory

Represents program areas on the Programs page.

**Fields:**
- `id` (string, required): Unique category identifier
- `name` (string, required): Category name (e.g., "Cultural Programming")
- `description` (markdown, required): Category description
- `icon` (string, optional): Icon identifier
- `order` (number, required): Display order

**Relationships:**
- Has many `Program`

**Example:**
```yaml
id: "cultural-programming"
name: "Cultural Programming & Community Engagement"
description: "Inclusive, intergenerational cultural events that celebrate Pan-African heritage."
icon: "festival"
order: 1
```

---

### 8. Program

Represents individual programs/services offered by the organization.

**Fields:**
- `id` (string, required): Unique program identifier
- `categoryId` (string, required): Parent category (foreign key)
- `name` (string, required): Program name (e.g., "Cultural Festivals & Concerts")
- `description` (markdown, required): Program description
- `icon` (string, optional): Icon identifier
- `order` (number, required): Display order within category

**Relationships:**
- Belongs to `ProgramCategory`

**Example:**
```yaml
id: "prog-festivals"
categoryId: "cultural-programming"
name: "Cultural Festivals & Concerts"
description: "Large-scale community celebrations featuring live music, dance, art, and food from across the African diaspora."
icon: "music"
order: 1
```

---

### 9. ImpactMetric

Represents impact statistics displayed on the Home page.

**Fields:**
- `id` (string, required): Unique metric identifier
- `label` (string, required): Metric label (e.g., "Community Members Engaged")
- `value` (string, required): Metric value (e.g., "5,000+", "50")
- `description` (string, optional): Additional context
- `icon` (string, optional): Icon identifier
- `order` (number, required): Display order

**Validation Rules:**
- For v1, values can be goal-oriented (e.g., "Our goals for the first year...")
- Update with actual metrics as data becomes available

**Example:**
```yaml
id: "metric-community"
label: "Community Members Engaged"
value: "5,000+"
description: "Annual goal for first year"
icon: "users"
order: 1
```

**Full Metrics Set:**
```yaml
- { id: "metric-community", label: "Community Members Engaged", value: "5,000+", order: 1 }
- { id: "metric-artists", label: "Artists & Creatives Supported", value: "100+", order: 2 }
- { id: "metric-events", label: "Events Hosted Per Year", value: "25+", order: 3 }
- { id: "metric-youth", label: "Youth Programs", value: "12+", order: 4 }
```

---

### 10. DonationTier

Represents suggested donation amounts on the Donate page.

**Fields:**
- `id` (string, required): Unique tier identifier
- `amount` (number, required): Donation amount (USD)
- `impact` (string, required): What this donation supports (e.g., "Pays one artist")
- `order` (number, required): Display order (ascending by amount)

**Example:**
```yaml
id: "donate-25"
amount: 25
impact: "Supplies for youth arts workshops"
order: 1
```

**Full Tier Set:**
```yaml
- { id: "donate-25", amount: 25, impact: "Supplies for youth arts workshops", order: 1 }
- { id: "donate-50", amount: 50, impact: "Supports a small cultural activity", order: 2 }
- { id: "donate-100", amount: 100, impact: "Pays one artist or performer", order: 3 }
- { id: "donate-250", amount: 250, impact: "Supports staging or sound equipment", order: 4 }
- { id: "donate-500", amount: 500, impact: "Funds a complete workshop", order: 5 }
- { id: "donate-1000", amount: 1000, impact: "Supports a full showcase segment", order: 6 }
```

---

### 11. ContactInquiryType

Represents reasons people might contact the organization (for Contact page).

**Fields:**
- `id` (string, required): Unique type identifier
- `label` (string, required): Display label (e.g., "Sponsorship or Partnership")
- `description` (string, optional): Additional guidance
- `order` (number, required): Display order

**Example:**
```yaml
id: "inquiry-sponsorship"
label: "Sponsorship or Partnership"
description: "Interested in partnering with Afro-World? Let's talk."
order: 1
```

**Full Set:**
```yaml
- { id: "inquiry-sponsorship", label: "Sponsorship or Partnership", order: 1 }
- { id: "inquiry-booking", label: "Booking & Event Inquiries", order: 2 }
- { id: "inquiry-volunteer", label: "Volunteer Interest", order: 3 }
- { id: "inquiry-media", label: "Media Inquiries", order: 4 }
- { id: "inquiry-general", label: "General Questions", order: 5 }
```

---

### 12. SiteConfiguration

Represents global site settings and branding.

**Fields:**
- `organizationName` (string, required): "Afro-World Entertainment PDX"
- `tagline` (string, required): "Culture · Community · Creativity"
- `location` (string, required): "Portland, Oregon"
- `email` (string, required): Primary contact email
- `phone` (string, optional): Primary phone number
- `socialMedia` (object, optional): Social media handles
  - `facebook` (string, optional)
  - `instagram` (string, optional)
  - `twitter` (string, optional)
  - `linkedin` (string, optional)
- `donateUrl` (string, required): Primary donate CTA URL
- `mailingListUrl` (string, optional): Newsletter signup URL

**Example:**
```yaml
organizationName: "Afro-World Entertainment PDX"
tagline: "Culture · Community · Creativity"
location: "Portland, Oregon"
email: "info@awepdx.org"
phone: "(503) 555-0123"
socialMedia:
  facebook: "https://facebook.com/awepdx"
  instagram: "https://instagram.com/awepdx"
donateUrl: "/donate"
```

---

## Content Storage Strategy (v1)

### Astro Content Collections

For v1, content will be stored in Astro Content Collections as Markdown/YAML files:

```text
src/content/
├── pages/
│   ├── home.md
│   ├── about.md
│   ├── programs.md
│   ├── events.md
│   ├── donate.md
│   ├── sponsors.md
│   └── contact.md
│
├── programs/
│   ├── festivals.md
│   ├── food-showcases.md
│   ├── arts-crafts.md
│   └── [...]
│
├── config/
│   ├── navigation.yaml
│   ├── site.yaml
│   ├── sponsorship-tiers.yaml
│   ├── donation-tiers.yaml
│   └── impact-metrics.yaml
│
└── schema.ts  # TypeScript schema definitions
```

### Schema Definition Example (TypeScript)

```typescript
// src/content/schema.ts
import { z, defineCollection } from 'astro:content';

const pagesCollection = defineCollection({
  schema: z.object({
    title: z.string().max(60),
    metaDescription: z.string().min(150).max(160),
    metaKeywords: z.array(z.string()).optional(),
    canonicalUrl: z.string().url(),
    ogImage: z.string().optional(),
    layout: z.enum(['home', 'standard', 'donate', 'contact']),
    publishedAt: z.date(),
    updatedAt: z.date().optional(),
    status: z.enum(['draft', 'published']),
  }),
});

const programsCollection = defineCollection({
  schema: z.object({
    categoryId: z.string(),
    name: z.string(),
    description: z.string(),
    icon: z.string().optional(),
    order: z.number(),
  }),
});

export const collections = {
  pages: pagesCollection,
  programs: programsCollection,
};
```

---

## Migration Path to CMS (v2+)

When ready to integrate a CMS, the entities defined here will map directly to CMS content types:

### Astro Studio Migration
- Each entity becomes a **Content Type** in Astro Studio
- Fields map 1:1 from YAML to Studio fields
- Non-technical editors can update content via Studio UI
- Content remains in Content Collections (Studio syncs to Git)

### Headless CMS Migration (Contentful/Sanity/Strapi)
- Each entity becomes a **Content Model** in the CMS
- Fields map to CMS field types (text, rich text, media, relationship)
- Update Astro Content Collections to fetch from CMS API
- Rebuild and redeploy when content changes

---

## Validation & Quality Checklist

### Content Quality
- [ ] All `metaDescription` fields are 150-160 characters
- [ ] All images have descriptive `alt` text (WCAG 2.1 AA)
- [ ] All CTAs use clear action verbs
- [ ] All URLs are valid and tested

### Accessibility (WCAG 2.1 AA)
- [ ] All images have `alt` attributes
- [ ] All forms have associated labels
- [ ] All interactive elements have accessible names
- [ ] Color contrast ratio ≥ 4.5:1 for text

### SEO
- [ ] All pages have unique `metaDescription`
- [ ] All pages have unique `title` (30-60 characters)
- [ ] All pages have canonical URLs
- [ ] Schema markup implemented (Organization, LocalBusiness)

### Performance
- [ ] All images optimized (WebP format, <500 KB)
- [ ] All images lazy-loaded (except above-the-fold)
- [ ] All videos hosted externally or lazy-loaded

---

## Summary

This data model defines **12 core entities** for the AWE_PDX nonprofit website:

1. **Page**: 7 main pages (Home, About, Programs, Events, Donate, Sponsors, Contact)
2. **ContentSection**: Sections within pages (Hero, Stats, Text, etc.)
3. **CallToAction**: Action buttons/links throughout site
4. **MediaAsset**: Images, videos, icons
5. **NavigationItem**: Global navigation menu
6. **SponsorshipTier**: 5 sponsorship levels (Bronze → Diamond)
7. **ProgramCategory**: Program groupings
8. **Program**: Individual programs/services
9. **ImpactMetric**: Impact statistics for Home page
10. **DonationTier**: Suggested donation amounts
11. **ContactInquiryType**: Contact form categories
12. **SiteConfiguration**: Global site settings

**v1 Implementation**: Content stored in Astro Content Collections (Markdown/YAML)
**v2+ Migration**: Ready for CMS integration (Astro Studio or headless CMS)

All entities are designed to be:
- ✅ **Accessible**: WCAG 2.1 AA compliant
- ✅ **SEO-optimized**: Proper metadata and structure
- ✅ **Future-ready**: Easy CMS migration path
- ✅ **Performant**: Optimized for fast page loads
