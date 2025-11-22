# Specification: Afro-World Entertainment PDX Website (v1)

> This spec describes WHAT the Afro-World Entertainment PDX (AWE_PDX) website
> must do and WHY, for version 1 of the project. Implementation details,
> frameworks, and libraries belong in the **plan**, guided by the project
> constitution.

---

## 1. Problem & Opportunity

Afro-World Entertainment PDX is a nonprofit cultural organization that needs a
central, trustworthy, and inspiring online presence.

Currently:

- Potential **donors** and **sponsors** lack a clear place to understand the
  organization’s mission, impact, and funding needs.
- **Grant reviewers** need quick access to organizational information,
  programs, and impact metrics in a professional format.
- **Community members** and **artists** do not have a consistent, up-to-date
  resource to discover programs, events, and ways to collaborate.

The website must solve this by providing:

- A **compelling narrative** of who the organization is and why it matters.
- **Clear pathways** to donate, sponsor, or partner.
- **Accessible information** about programs, events, and impact.
- A **professional presentation** suitable for grants and institutional partners.

---

## 2. Goals & Non-Goals

### 2.1 Primary Goals (v1)

1. **Explain the organization clearly**
   - Present vision, mission, and story in an inspiring but concise way.

2. **Support fundraising**
   - Enable visitors to understand how to support (donations, sponsorships,
     partnerships) and to easily take action.

3. **Show programs & activities**
   - Provide clear descriptions of the core programs and offerings
     (cultural events, youth programs, event services).

4. **Show events & engagement opportunities**
   - Provide an overview of the types of events hosted and how to get involved.
   - For v1, this can be descriptive with room to grow into dynamic listings.

5. **Enable contact & collaboration**
   - Make it easy for sponsors, partners, and community members to reach out.

6. **Look credible for grants**
   - Present an organizational overview consistent with grant narratives:
     mission, programs, community need, target populations, impact goals.

### 2.2 Non-Goals (v1)

- Complex event ticketing or registration system.
- Full CMS integration for content editing.
- Multi-language support.
- Member login or user accounts.
- Custom dashboards or analytics for donors.

These can be considered for future versions and must be explicitly added to an
updated spec.

---

## 3. Primary User Personas

### 3.1 Individual Donor (“Supporter”)

- Wants to see **who** the organization is and **why** they should trust them.
- Needs a quick way to understand impact and contribute financially.
- May not be deeply technical; prefers straightforward language and CTAs.

**Key outcomes:**

- Understand the mission in under 2 minutes.
- See examples of programs or events.
- Find and click a donation CTA or be guided to the donation path.

---

### 3.2 Grant Reviewer / Foundation Staff

- Has limited time and reads many applications.
- Needs to verify:
  - Mission alignment with funding priorities.
  - Programs and target populations.
  - Evidence of capacity and impact.
- Looks for professional, well-structured information.

**Key outcomes:**

- Quickly find an “About / Organizational Profile” section.
- See clear program descriptions and impact goals.
- Confirm the organization is real, active, and aligned with its stated mission.

---

### 3.3 Corporate Sponsor / Partner

- Looks for meaningful **brand alignment with equity, culture, and community**.
- Wants to know:
  - Event audience type and size.
  - Sponsorship tiers and benefits.
  - Contact process and next steps.

**Key outcomes:**

- Find a structured “Sponsors” page with sponsorship levels.
- Understand how their brand will be visible.
- Easily reach out via contact info or form.

---

### 3.4 Community Member / Attendee

- Wants to attend or participate in cultural events.
- Needs to know what kind of events exist and how to stay informed.

**Key outcomes:**

- Understand the kinds of events Afro-World hosts.
- See how to stay updated (mailing list, social media).
- Reach out if they want to collaborate or attend.

---

### 3.5 Artist / Vendor / Performer

- Seeks opportunities for performance, vending, or collaboration.
- Wants to know if the organization is professional and supportive.

**Key outcomes:**

- See that Afro-World works with artists/vendors.
- Learn what types of collaborations exist (DJs, bands, chefs, dancers, etc.).
- Find contact details and what information to provide when reaching out.

---

## 4. Global Requirements (All Pages)

These requirements apply across the entire website:

1. **Global Navigation**
   - A persistent top navigation bar with links to:
     - Home
     - About
     - Programs
     - Events
     - Donate
     - Sponsors
     - Contact
   - Navigation should make it obvious where the user is (active link styling).

2. **Footer**
   - Contains:
     - Organization name
     - Location (Portland, Oregon)
     - Short tagline (e.g., “Culture · Community · Creativity”)
     - Optional social media or newsletter references (even if static for v1)

3. **Branding & Tone**
   - Use consistent color palette and typography described in the constitution.
   - Copywriting should reflect the warm, community-oriented, yet professional
     tone expected of a nonprofit speaking to donors and partners.

4. **CTAs**
   - The primary CTA **“Donate”** must be discoverable from most pages.
   - Secondary CTAs: Contact, Partner, Become a Sponsor, Learn More.

5. **Responsiveness**
   - The site must be fully usable on mobile, tablet, and desktop.

6. **Accessibility**
   - Semantic structure and descriptive headings.
   - Accessible CTAs and content layout.

---

## 5. Detailed Page-Level Specifications

### 5.1 Home Page (`/`)

**Purpose:**  
Serve as the main entry point for all audiences, summarizing who Afro-World is,
what it does, and how visitors can support or engage.

**Content & Sections:**

1. **Hero Section**
   - Short, bold headline that positions Afro-World:
     - Example: “Where African Culture Comes Alive in Oregon.”
   - Subheading summarizing mission and role in the community.
   - Primary CTA: “Support Our Work” (routes to `/donate`).
   - Optional secondary CTA: “Learn About Our Programs” (routes to `/programs`).

2. **Mission Summary**
   - Brief paragraph explaining the mission:
     - Preserve, promote, and celebrate Pan-African culture through events,
       programs, and community-centered initiatives.

3. **Impact Snapshot**
   - 3–4 high-level metrics (real or goal targets), such as:
     - Community members engaged
     - Artists & creatives supported
     - Events hosted per year
   - For v1, these may be **goal-oriented metrics** (“Our goals for the first
     year...”) if real numbers are not yet available.

4. **What We Do Overview**
   - Short bulleted or paragraph overview summarizing:
     - Cultural festivals & concerts
     - Food & culinary events
     - Arts & crafts and fashion showcases
     - Youth & family programs
     - Event services for partners

5. **Support & Engagement Teaser**
   - Short copy pointing to:
     - Donate
     - Sponsor
     - Partner / Contact

**User Outcomes:**

- Understand the essence of Afro-World in under a minute.
- Know what kind of organization this is.
- See a clear path to donate or learn more.

---

### 5.2 About Page (`/about`)

**Purpose:**  
Provide the deeper story, mission, vision, and organizational context that donors
and grant reviewers look for.

**Content & Sections:**

1. **Intro / Our Story**
   - Background on why Afro-World Entertainment PDX was created.
   - Connection to the Pan-African community and Oregon’s cultural landscape.

2. **Vision**
   - Articulate the long-term aspiration:
     - A thriving, inclusive cultural ecosystem where African and Afro-descendant
       communities are visible, valued, and empowered.

3. **Mission**
   - Clear, specific mission statement with emphasis on cultural programming,
     community engagement, and economic opportunity for creatives.

4. **Organizational Role**
   - Explanation of how Afro-World serves as:
     - Cultural platform
     - Connector between communities and institutions
     - Supporter of artists and minority-owned businesses

5. **Leadership / Founder**
   - Short founder or leadership bio (can be expanded later):
     - Experience in arts, culture, and community work.
     - Motivation for starting the organization.
     - Focus on authenticity, integrity, and impact.

**User Outcomes:**

- Donors and grant reviewers trust that this is a serious, well-thought-out
  organization.
- Sponsors see alignment with values such as equity, representation, and
  community impact.

---

### 5.3 Programs Page (`/programs`)

**Purpose:**  
Clearly describe Afro-World’s key program areas and event services so that funders,
partners, and community members understand what the organization actually does.

**Sections:**

1. **Cultural Programming & Community Engagement**
   - Explanation of inclusive, intergenerational cultural events.
   - Sub-sections for:
     - Cultural festivals & concerts
     - Food showcases & cooking demonstrations
     - Arts & crafts exhibitions and markets
     - Fashion shows & cultural runway events
     - Educational workshops
     - Youth & family cultural programming

2. **Event Services & Artist Empowerment**
   - Description of professional services:
     - DJs, bands, dancers, performers
     - Sound, staging, lighting
     - Decor and production materials
     - Chefs, caterers, culinary activations
   - Emphasis that hiring Afro-World for event services supports artists and
     helps sustain nonprofit programs.

3. **Who We Serve**
   - List the communities and partners served (African and Afro-diasporic
     residents, youth, artists, schools, community organizations, etc.).

4. **Future Initiatives**
   - Brief mention of upcoming or aspirational programs:
     - Youth Cultural Academy
     - Artist development/residencies
     - Women in cultural entrepreneurship
     - School partnerships

**User Outcomes:**

- Funders and sponsors understand the breadth and structure of programming.
- Artists and partners recognize opportunities for collaboration.

---

### 5.4 Events Page (`/events`)

**Purpose:**  
Show the types of events Afro-World produces and how people can engage, with room
to grow into a dynamic calendar in future phases.

**Sections:**

1. **Event Philosophy**
   - Text describing how events build community, teach culture, and celebrate
     identity.

2. **Types of Events**
   - Bullet list with descriptions:
     - Cultural festivals
     - Concerts & live performances
     - Culinary events
     - Fashion & style shows
     - Workshops & panels
     - Youth & family days

3. **Upcoming Events (v1)**
   - For v1, this can be a **static section** or a general statement:
     - “Our event calendar is in development; join our mailing list or contact
       us to learn about upcoming events.”
   - Future versions may connect to a live event source.

4. **Host an Event with Us**
   - Explanation of how organizations can partner with Afro-World to co-host or
     enhance events.
   - CTA to contact page.

5. **Past / Signature Events (Static in v1)**
   - Placeholder copy describing that past events and galleries will be added,
     demonstrating future intent and impact storytelling.

**User Outcomes:**

- Understand the variety of events.
- Know how to inquire about collaboration or programming.

---

### 5.5 Donate Page (`/donate`)

**Purpose:**  
Serve as the central place for supporters to understand the impact of giving and
take the next step toward donating (even if the final donation is processed by an
external service).

**Sections:**

1. **Why Your Support Matters**
   - Narrative explaining how donations directly support:
     - Youth programs
     - Cultural events
     - Artist support and stipends
     - Community access and education

2. **Impact of Donations**
   - Tiered examples such as:
     - $25 – supplies for youth arts workshops
     - $50 – supports a small cultural activity
     - $100 – pays one artist or performer
     - $250 – supports staging or sound
     - $500 – funds a workshop
     - $1,000+ – supports a full showcase segment

3. **Ways to Give**
   - One-time gift
   - Monthly support
   - Corporate sponsorship (link to Sponsors page)
   - In-kind contributions (venue, equipment, catering, etc.)

4. **Donation CTA**
   - Clear call-to-action leading to:
     - An embedded donation form OR
     - A clear “Donate via [platform]” button (actual integration details belong
       in the plan).

**User Outcomes:**

- Feel emotionally and logically convinced that Afro-World is worth supporting.
- See exactly how funds are used.
- Take an action toward donating.

---

### 5.6 Sponsors Page (`/sponsors`)

**Purpose:**  
Explain the value of sponsoring Afro-World and present sponsor tiers / benefits in
a clear, professional way.

**Sections:**

1. **Why Sponsor Afro-World?**
   - Alignment with diversity, equity, cultural representation, and community
     engagement.
   - Exposure to audiences and association with positive social impact.

2. **Sponsorship Levels**
   - Structured tiers with benefits:
     - Bronze
     - Silver
     - Gold
     - Platinum
     - Diamond
   - Each tier has:
     - Contribution range
     - Branding/visibility benefits
     - Complimentary tickets
     - Opportunities for activation (e.g., vendor table, speaking moment).

3. **In-Kind & Community Partnerships**
   - A section describing non-financial support:
     - Venues, equipment, food, marketing, pro-bono services.

4. **How to Become a Sponsor**
   - Clear next steps:
     - “Email us at…”
     - “Fill out our contact form…”
   - CTA linked to Contact page.

**User Outcomes:**

- Corporate partners understand sponsorship options and benefits.
- They see Afro-World as a credible partner.
- They know exactly how to initiate a sponsorship conversation.

---

### 5.7 Contact Page (`/contact`)

**Purpose:**  
Provide a straightforward way for donors, sponsors, artists, and community
members to contact the organization with clear context.

**Sections:**

1. **Contact Information**
   - Email address
   - Phone number (if available)
   - City / region (Portland, Oregon)

2. **Reasons to Reach Out**
   - A short list of use cases:
     - Sponsorship or partnership
     - Booking and event inquiries
     - Volunteer interest
     - Media inquiries
     - General questions

3. **Booking & Event Inquiries**
   - List the fields or information request (even if the “form” is just
     suggested content for an email in v1):
     - Name / organization
     - Type of event
     - Date, time, location
     - Audience size
     - Type of support requested (DJs, performers, staging, etc.)
     - Additional notes

4. **Partnership & Sponsorship Section**
   - Brief text pointing sponsors to the sponsor tiers and inviting them to
     request the sponsorship deck.

5. **Stay Connected**
   - Mention social media and/or mailing list (even if static for v1).

**User Outcomes:**

- Understand how to contact Afro-World for their specific case.
- Feel welcomed and encouraged to reach out.

---

## 6. Cross-Cutting Future Enhancements (Beyond v1)

These are explicitly **out of scope for v1**, but the spec acknowledges them
as future directions:

- Dynamic events calendar with integration to an events source or CMS.
- Blog or news section featuring stories, recaps, and artist highlights.
- Multi-language content (e.g., English + French).
- Admin or editor interface for non-technical staff to update content.
- Rich media galleries (photos, video embeds) for past events.

These enhancements require an updated spec and corresponding plan before
implementation.

---

## 7. Acceptance Criteria (v1)

The AWE_PDX website will be considered **v1 complete** when:

1. All pages described above (Home, About, Programs, Events, Donate,
   Sponsors, Contact) are implemented and reachable from navigation.

2. Each page:
   - Has content aligned with this specification.
   - Uses consistent branding and tone.
   - Contains at least one relevant CTA.

3. Global navigation and footer work on desktop and mobile.

4. Donors, sponsors, and grant reviewers can:
   - Understand the mission, programs, and impact goals.
   - Identify how to support Afro-World (donate, sponsor, partner).
   - Easily find contact information.

5. The site passes a basic accessibility and responsiveness review:
   - No critical layout breakage on mobile.
   - CTAs and navigation are accessible via keyboard.

6. The spec, plan, and tasks are checked into version control and updated to
reflect the implemented v1 state.

---
