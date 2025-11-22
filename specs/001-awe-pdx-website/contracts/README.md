# API Contracts

This directory contains OpenAPI 3.0 specifications for the AWE_PDX website API endpoints.

## Files

### 1. `contact-form.yaml`
- **Purpose**: Contact form submission API
- **Implementation (v1)**: Netlify Forms (server-side form handling)
- **Future (v2+)**: Custom API endpoint for more control

**Key Endpoints:**
- `POST /api/contact`: Submit contact form with validation

**Supported Inquiry Types:**
- Sponsorship or Partnership
- Booking & Event Inquiries
- Volunteer Interest
- Media Inquiries
- General Questions

---

### 2. `donation-integration.yaml`
- **Purpose**: Donation processing via Stripe
- **Implementation (v1)**: Stripe Checkout (embedded or redirect)
- **Future (v2+)**: Custom donation API with Stripe integration

**Key Endpoints:**
- `POST /api/donations/create-checkout-session`: Create Stripe Checkout session
- `POST /api/donations/webhook`: Handle Stripe webhook events
- `GET /api/donations/receipt`: Retrieve donation receipt (v2+)

**Payment Details:**
- **Processor**: Stripe
- **Rate**: 2.2% + $0.30 per transaction (nonprofit rate)
- **Security**: PCI Level 1 compliant
- **Payment Methods**: Credit/debit cards, Apple Pay, Google Pay, ACH

**Donation Types:**
- One-time donations
- Recurring monthly donations

**Fund Designations:**
- General operating fund
- Youth programs
- Cultural events
- Artist support
- Community access

---

## Usage

### Viewing Contracts

You can view these OpenAPI specifications using:

1. **Swagger Editor**: https://editor.swagger.io/
   - Copy/paste YAML content or import files

2. **Redoc**: Generate beautiful API documentation
   ```bash
   npx @redocly/cli build-docs contracts/contact-form.yaml -o docs/contact-form.html
   ```

3. **VS Code Extension**: OpenAPI (Swagger) Editor extension

### Validation

Validate OpenAPI specifications:

```bash
npx @redocly/cli lint contracts/contact-form.yaml
npx @redocly/cli lint contracts/donation-integration.yaml
```

### Generating Client Code

Generate TypeScript client code from OpenAPI specs:

```bash
npx openapi-typescript contracts/contact-form.yaml -o src/types/contact-form.ts
npx openapi-typescript contracts/donation-integration.yaml -o src/types/donations.ts
```

---

## Implementation Notes

### v1 Implementation

**Contact Form:**
- Use Netlify Forms for server-side handling (zero custom backend code)
- Add `netlify` attribute to HTML form
- Netlify captures submissions and sends email notifications

**Donations:**
- Use Stripe Checkout in embedded or redirect mode
- Minimal custom backend code (just create checkout session)
- Stripe handles payment processing, PCI compliance, and receipts

### v2+ Implementation

**Contact Form:**
- Replace Netlify Forms with custom API endpoint
- Add CRM integration (Salesforce Nonprofit Cloud or Neon CRM)
- Store inquiries in database for tracking and follow-up

**Donations:**
- Custom donation API with more control
- Advanced features:
  - Donor dashboard (view donation history)
  - Recurring donation management (update/cancel)
  - Impact tracking (show how donations are used)
  - Donor recognition (public honor roll, optional)

---

## Security Considerations

### Contact Form
- ✅ **Input Validation**: All fields validated (length, format)
- ✅ **Honeypot Field**: Spam prevention (hidden field that should remain empty)
- ✅ **Rate Limiting**: Prevent abuse (Netlify handles this)
- ✅ **HTTPS**: All submissions encrypted in transit
- ✅ **Email Sanitization**: Prevent injection attacks

### Donations
- ✅ **PCI Compliance**: Stripe is PCI Level 1 compliant
- ✅ **No Card Data Stored**: Card info never touches our servers
- ✅ **Webhook Signature Verification**: Prevent fraudulent webhook calls
- ✅ **HTTPS**: All transactions encrypted
- ✅ **Idempotency**: Prevent duplicate charges
- ✅ **Amount Validation**: Minimum $1.00, maximum reasonable limit

---

## Testing

### Contact Form Testing

**Valid Submission:**
```json
{
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "inquiryType": "sponsorship",
  "organization": "Example Corp",
  "message": "We're interested in sponsoring your upcoming festival."
}
```

**Booking Inquiry:**
```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "phone": "(503) 555-1234",
  "inquiryType": "booking",
  "eventDetails": {
    "eventType": "Corporate cultural celebration",
    "date": "2025-06-15",
    "time": "18:00",
    "location": "Portland Convention Center",
    "audienceSize": 500,
    "servicesRequested": ["djs", "sound", "lighting"]
  },
  "message": "We'd like to book entertainment for our corporate event."
}
```

### Donation Testing

**One-time Donation:**
```json
{
  "amount": 5000,
  "donorName": "Jane Doe",
  "donorEmail": "jane.doe@example.com",
  "donationType": "one-time",
  "fundDesignation": "youth-programs",
  "coverProcessingFees": false,
  "mailingListOptIn": true
}
```

**Recurring Monthly Donation:**
```json
{
  "amount": 2500,
  "donorName": "John Smith",
  "donorEmail": "john@example.com",
  "donationType": "monthly",
  "fundDesignation": "general",
  "coverProcessingFees": true
}
```

**Test Cards (Stripe):**
- Success: `4242 4242 4242 4242`
- Declined: `4000 0000 0000 0002`
- Requires Authentication: `4000 0025 0000 3155`

---

## Monitoring & Analytics

### Key Metrics to Track

**Contact Form:**
- Submission rate (conversions from page visits)
- Inquiry type distribution
- Response time to inquiries
- Spam submissions (honeypot catches)

**Donations:**
- Donation conversion rate (donate page → completed payment)
- Average donation amount
- One-time vs recurring ratio
- Fund designation preferences
- Processing fee coverage rate
- Abandoned checkout rate

### Error Tracking

Monitor these error scenarios:
- Validation failures (client-side vs server-side)
- Payment failures (declined cards, network issues)
- Webhook delivery failures
- Form submission failures

---

## Compliance

### GDPR / CCPA
- Collect only necessary information
- Provide clear privacy policy
- Allow opt-out from mailing list
- Secure data storage (encrypted at rest and in transit)

### Nonprofit Tax Requirements
- Provide donation receipts with EIN
- Track donation amounts for tax reporting
- Support anonymous donations (optional)
- Maintain donation records for 7 years

---

## Future Enhancements (v2+)

### Contact Form
- [ ] CRM integration (Salesforce, Neon CRM)
- [ ] Auto-responder emails
- [ ] Inquiry status tracking dashboard
- [ ] File upload support (for media kits, proposals)

### Donations
- [ ] Donor dashboard (view history, update recurring)
- [ ] Impact tracking (show how donations are used)
- [ ] Donor recognition (public honor roll)
- [ ] Stock/cryptocurrency donations
- [ ] Employer matching integration
- [ ] Memorial/tribute donations
- [ ] Pledges (commit now, pay later)

---

## Support

For questions about these API contracts, contact:
- **Technical**: tech@awepdx.org
- **General**: info@awepdx.org
