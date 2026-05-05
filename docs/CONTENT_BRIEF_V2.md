# Allekirjoitus.fi v2 - Content Brief for Elementor Build

**Date:** 2026-03-30
**Visual reference:** Open `index_v2.html` in browser to see exact layout
**Live v1:** https://allekirjoitus-design-system.vercel.app/website/en/
**For:** Una (Elementor build) + Jelena (copy review)

---

## Page Structure Overview

| # | Section | Content |
|---|---------|---------|
| 1 | Header/Nav | Platform, Pricing, FAQ, API, Contact + Log in + FI/EN |
| 2 | Hero | Headline + subtitle + CTA |
| 3 | Service Explainer | How it works (3 steps) + key points |
| 4 | Client Logos | Trusted by - 5 logos |
| 5 | Platform Capabilities | 4 feature cards |
| 6 | Signing Methods | 3 method cards (AES, SES, QES) |
| 7 | Pricing | Enterprise + 3 self-service packages |
| 8 | Technical & Legal Assurance | 5 bullet points |
| 9 | FAQ | 11 questions |
| 10 | Contact | Form + company details |
| 11 | Footer | Copyright |

---

## Section 1: Header / Navigation

**Nav links:** Platform | Pricing | FAQ | API | Contact
**Button:** Log in
**Language switcher:** FI | EN

---

## Section 2: Hero

**Headline (H1):** Secure Digital Signing Made Simple

**Subtitle:** Allekirjoitus.fi (formerly Telia Sign) is a flexible e-signature platform for businesses of all sizes. Strong authentication via Finnish Bank ID and Mobile ID, customizable workflows, and full API access.

**CTA Button:** Contact Us

---

## Section 3: Service Explainer

**Headline (H2):** Sign Documents Digitally. Verify Identity Securely.

**Body:** Allekirjoitus.fi is an e-signature platform built for the Finnish market. Send documents for signing, recipients authenticate with their bank credentials, and you get legally binding documents back - signed, sealed, and independently verifiable.

### Process Flow (3 steps)

| Step | Title | Description |
|------|-------|-------------|
| 1 | Send | Upload your documents and add signers via portal or API |
| 2 | Sign | Signers verify identity with Finnish Bank ID or Mobile ID |
| 3 | Done | Receive tamper-proof PDF with embedded digital certificate |

### Key Points
- No accounts needed for signers - they use credentials they already have
- All main Finnish signing methods supported - Bank ID, Mobile ID, and more
- Works in Adobe Reader offline - no vendor lock-in

---

## Section 4: Client Logos

**Heading:** Trusted by

**Logos:** LahiTapiola | Aktia | KPMG | Keyloop | Fennia

---

## Section 5: Platform Capabilities

**Headline (H2):** Platform Capabilities

### Card 1: Automate Your Workflows
Connect signing to your existing systems through our API. Contracts flow automatically from creation to archive.
- API and webhook integration
- Auto-archive to your document management
- Generate documents from your own data

### Card 2: Enterprise Security
Every signer verified, every department with its own rules.
- Single Sign-On via Microsoft Entra ID
- Configurable authentication per department
- Full eIDAS compliance (AES, SES, QES)

### Card 3: Your Brand, Not Ours
Your signatories see your company at every step.
- Custom domain and branded portal
- Your logo on emails, notifications, and signed PDFs
- Per-business-unit branding

### Card 4: Smart Forms
Collect data and get it signed in one flow.
- Custom forms embedded on your website
- Conditional logic and multi-language support
- Data flows directly to your backend

---

## Section 6: Signing Methods

**Headline (H2):** Signing Methods

### Card 1: Advanced Electronic Signature
- **Badge:** Standard
- **Description:** EU eIDAS compliant signatures with strong identification. The default for legally binding agreements.
- **Methods:** Finnish Bank IDs, Mobile ID, Nordic-Baltic eIDs
- **Use Cases:** Commercial contracts, employment agreements, loan documents, public sector
- **Price:** EUR 0.80/signatory

### Card 2: Simple Electronic Signature
- **Badge:** Flexible
- **Description:** Agile signing for lower-risk scenarios when strong authentication is not required.
- **Methods:** SMS OTP, Email OTP, Touch signature (InkSign)
- **Use Cases:** Delivery confirmations, internal approvals, B2C acknowledgments
- **Price:** EUR 0.65/signatory
- **Note:** Enterprise tier only

### Card 3: Qualified Electronic Signature
- **Badge:** Highest Assurance
- **Description:** The highest level of electronic signature under EU eIDAS - equivalent to a handwritten signature across all EU member states.
- **Methods:** Smart-ID, Finnish ID card
- **Use Cases:** Cross-border agreements, regulated industries, public sector, financial services
- **Price:** EUR 0.95/signatory
- **Note:** Enterprise tier only

---

## Section 7: Pricing

**Headline (H2):** Pricing

### Enterprise Platform
- **Subtitle:** For integration, API access, and custom workflows
- **Price:** EUR 275/mo
- **Includes:**
  - Unlimited users with SSO
  - Full API & webhooks
  - Custom branding
- **Transaction Pricing:**
  - Strong Signing (AES): EUR 0.80
  - Light Signing (SES): EUR 0.65
  - SMS Messages: EUR 0.10
  - Qualified Signing (QES): EUR 0.95
- **CTA Button:** Contact Us
- **Link:** View full pricing ->

### Self-Service Packages
**Subheading:** Ready-to-use portal for small teams

| Package | Price | Signatures/mo | Users | CTA |
|---------|-------|--------------|-------|-----|
| S | EUR 15/mo | 10 | 1 | Contact Us |
| M | EUR 45/mo | 35 | Up to 5 | Contact Us |
| L | EUR 85/mo | 80 | Up to 10 | Contact Us |

**Footnote:** Additional signatures EUR 1.50 each. Prices VAT 0%.

---

## Section 8: Technical & Legal Assurance

**Headline (H2):** Technical & Legal Assurance

- EU eIDAS Regulation compliant
- PAdES format with digital certificate
- Offline verification in Adobe Reader
- GDPR: You control, we process
- 90-day retention with API export

---

## Section 9: FAQ

**Headline (H2):** Frequently Asked Questions

### Q1: Is the signature legally binding and eIDAS compliant?
Yes. The service supports Advanced Electronic Signatures (AES), Simple Electronic Signatures (SES), and Qualified Electronic Signatures (QES) - all compliant with EU eIDAS Regulation. AES via Finnish Bank ID is the standard for most Nordic commercial contracts. QES via Smart-ID or Finnish ID card is available for situations requiring the highest legal assurance, such as cross-border agreements and regulated industries.

### Q2: How is personal data handled (GDPR)?
Unlike many consumer services, we operate strictly as the Data Processor acting on your instructions. You remain the Data Controller and retain full ownership of your customer data. We do not use your contract data for our own purposes.

### Q3: Can the signatures be verified independently?
Yes. We do not lock you in. All signed documents follow the PAdES (PDF Advanced Electronic Signature) standard. You can verify the validity of the signature, the digital seal, and the timestamp offline using standard software like Adobe Acrobat Reader, even if you stop using our service.

### Q4: Can we integrate Allekirjoitus.fi with our own systems?
Yes. The Enterprise Tier provides full access to our REST API using JSON technology. You can trigger signing requests, manage workflows, and retrieve signed files programmatically from your ERP, CRM, or HR systems. We also support Webhooks for real-time status updates (e.g., triggering a "Contract Signed" event in your Salesforce).

### Q5: Does the service support Single Sign-On (SSO)?
Yes. Enterprise clients can integrate with Microsoft Entra ID (Azure AD). This allows your employees to log in using their existing corporate credentials, and enables you to manage access rights via your own Active Directory groups.

### Q6: Can we customize the user experience?
Absolutely. The Enterprise Tier supports White-Labeling. You can host the signing portal on a custom domain (e.g., signing.yourcompany.fi), apply your brand colors/logos to the interface, and customize the email notification templates sent to signatories.

### Q7: What is the difference between Strong (AES) and Light (SES) signing?
**Strong (AES):** Uses Bank IDs or Mobile ID to prove identity. Required for high-value contracts. Cost: EUR 0.80/transaction.
**Light (SES):** Uses SMS/Email OTP or touchscreen drawing. Best for low-risk internal acknowledgments or delivery confirmations. Cost: EUR 0.65/transaction.

### Q8: Do you support "Reflection Periods" for consumer loans?
Yes. We support Review Requests which enforce a mandatory viewing time (e.g., 7 or 14 days) before the "Sign" button becomes active, ensuring compliance with consumer credit legislation.

### Q9: How are online forms handled?
We offer an E-Form Engine that converts PDF templates into interactive web forms. Data entered by the signer can be extracted as metadata and pushed directly to your backend systems via API, eliminating manual data entry.

### Q10: Is this a long-term archiving solution?
No. Allekirjoitus.fi is a signing pipeline, not a permanent archive. By default, documents are retained for 90 days (configurable up to 365 days for Enterprise) to allow for download. You must transfer signed documents to your own storage or use our API to push them automatically to your archive system upon completion.

### Q11: Where is the data hosted?
The service is hosted on Microsoft Azure infrastructure located within the European Union, ensuring data residency compliance.

---

## Section 10: Contact

**Headline (H2):** Get Started

**Body:** Tell us about your signing needs. We'll configure the right solution.

**Company:** SK ID Solutions AS
**Address:** Parnu mnt 141, 11314 Tallinn, Estonia (Delta Plaza, 5th floor)

### Contact Form Fields
- Name
- Email
- Message
- **Submit Button:** Send Message

---

## Section 11: Footer

Copyright 2026 Allekirjoitus.fi
