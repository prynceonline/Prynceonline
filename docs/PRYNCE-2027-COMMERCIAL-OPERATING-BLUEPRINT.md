# PRYNCE 2027 Commercial Operating Blueprint

**Owner:** Prince Shocker Links Enterprise  
**Master identity:** Prynce  
**Operating year:** 2027  
**Targets:** GHS 500,000 collected per month in Ghana and USD 500,000 collected per month internationally, tracked separately. These are planning targets, not achieved or forecast revenue.

## 1. Operating principles

- Convert existing, verified Prynce products and services into customer value and revenue.
- Preserve all working Wix, GitHub, Supabase, media, catalogue, customer and deployment assets.
- Repair and extend existing products; do not rebuild or duplicate systems without evidence.
- Prefer free/open-source and self-hosted tools. Avoid recurring subscriptions where a capable maintained alternative exists.
- Do not bypass payment-network, merchant, licensing, security, identity or legal requirements.
- Never store bank credentials, API secrets, payment keys, signing keys or personal customer data in Git.
- Distinguish leads, proposals, signed contracts, invoices, cleared collections and profit.
- Do not claim a payment, deal, customer, feature or deployment until independently verified.

## 2. Business and product portfolio

| Business/product | Commercial role | Initial revenue routes |
|---|---|---|
| Prynce Online | Technology services and ecosystem entry point | Websites, apps, automation, IT support, maintenance and corporate projects |
| PrynceX / ACTIVE marketplace | Commerce and customer acquisition | Vendor plans, sales commissions, promoted listings and business packages |
| PRYNCE ORIGINAL TV | Media distribution | Sponsorship, advertising and licensed distribution |
| PRYNCE CINEMA | Free-to-browse cinema experience | Sponsorship, clearly disclosed advertising and rights-holder distribution deals; no subscription charge during the free campaign |
| PRYNCE NEWS 24 | News and media | Sponsored campaigns, advertising and clearly labelled sponsored coverage |
| ACTIVE Homework | Education | School/institution partnerships and approved education services |
| PRYNCE SPORT | Sports media and information | Sponsorship and advertising; only rights-cleared media distribution |
| PRYNCE BIBLE | Bible and faith resource | Voluntary support or institution partnerships only where appropriate and transparently disclosed |
| Other verified Prynce projects | Sector-specific services | Price only after product, audience, delivery and rights are checked |

Do not place a paywall on PRYNCE CINEMA during the free-access awareness campaign. Do not imply that every title is playable or licensed unless the rights and playback checks confirm it.

## 3. Revenue target governance

The two monthly targets are independent:

- Ghana: GHS 500,000 collected.
- International: USD 500,000 collected.

A transaction is counted once, in its settlement currency. Foreign exchange conversions are for reporting only and must not inflate the combined collection figure.

Suggested initial GHS allocation for planning (revisit after 30 days of real sales data):

| Business | Monthly target |
|---|---:|
| Prynce Online | GHS 175,000 |
| PrynceX / ACTIVE | GHS 125,000 |
| PRYNCE NEWS 24 | GHS 75,000 |
| PRYNCE ORIGINAL TV | GHS 75,000 |
| PRYNCE CINEMA | GHS 50,000 |
| **Total** | **GHS 500,000** |

These are allocations, not commitments or evidence of demand. Do not use the same GHS allocation as a USD forecast; build an independent USD pipeline.

## 4. Central commercial operations

Maintain one commercial record system, with separate project/product records and reporting dimensions:

- Lead and contact ID
- Organisation and business category
- Consent/source and lawful basis for contact
- Product/service interest
- Assigned owner and next action
- Deal stage and expected value
- Currency and quote version
- Proposal and contract references
- Invoice and payment-provider references
- Amount invoiced, amount settled, fees, refunds and balance
- Referral partner and approved commission terms
- Audit timestamps and activity history

Suggested stages: New → Qualified → Contacted → Meeting booked → Proposal sent → Negotiation → Approval → Signed → Deposit received → Delivery → Final payment → Renewal / Closed lost.

Use role-based access and least privilege. Do not merge unrelated product databases merely to create a dashboard; integrate through explicit APIs or reporting views.

## 5. Open-source-first tool architecture

Select and test tools before deployment; do not add parallel infrastructure if existing systems already meet the need.

| Capability | Preferred approach |
|---|---|
| Core data | Existing Supabase PostgreSQL, Auth, RLS and Edge Functions |
| Source control | Existing GitHub repositories and protected branches |
| Web and product delivery | Existing Wix sites and GitHub Pages where already used |
| CRM | Evaluate self-hosted Twenty CRM or EspoCRM |
| Workflow automation | Evaluate self-hosted n8n or Activepieces; check license and hosting requirements |
| Invoicing / accounting | Evaluate ERPNext or Invoice Ninja; validate Ghana tax and accounting needs |
| Email campaigns | Evaluate self-hosted Listmonk or Mautic; use consent-based lists and unsubscribe controls |
| E-signatures | Evaluate OpenSign or another legally suitable provider; verify jurisdiction and audit-trail requirements |
| Analytics | Metabase and/or Supabase reporting views |
| Monitoring | GitHub Actions, health checks, logs, uptime checks and alerting |
| Browser QA | Playwright; accessibility and security scans in CI |
| Hosting for self-hosted tools | Existing infrastructure if suitable; otherwise compare low-cost VPS and self-hosted options |

Open-source software does not make hosting, SMS, email delivery, payment processing, domains or compliance costs automatically zero. Check licenses, maintenance, security and total operating cost before selection.

## 6. Payments and business accounts

The goal is a controlled settlement architecture, not indiscriminate account creation.

1. Create an approved register of legal entity, bank account, merchant account, currency, provider, settlement destination, account owner, verification status and products connected.
2. Use accounts owned by the contracting legal entity or an explicitly authorised entity.
3. Route each product's checkout and invoices to the approved merchant account for that product and currency.
4. Use provider-hosted checkout or tokenised payment methods; never store card details or payment secrets in frontend code.
5. Verify payments server-side using signed webhooks and provider transaction references.
6. Reconcile daily: gross payments, fees, refunds, chargebacks, net settlements and bank credits.
7. Keep separate GHS and USD ledgers and reconcile FX conversion separately.
8. Restrict refunds, payout changes, merchant-account changes and bank-detail changes to authorised approvers with audit logs.

Payment processors charge transaction fees and may require merchant verification, settlement-bank details and compliance checks. Do not bypass those controls. Account creation and activation require the owner's legal/business documentation and provider approval.

## 7. Current integration audit observations

Read-only inspection on 2027-01-01 found:

- GitHub account prynceonline is connected and has access to the existing repositories.
- Supabase organisation prynceonline has two active healthy projects: prynceonline's Project and MEDIA.
- Wix has 13 sites in the connected account.
- Prynceonline Wix site is published and has Wix Forms, Wix Invoices V2, Wix Payments and Wix Stores V3 installed. Its setup checklist still says payment options are not set up.
- ACTIVE Prynce App Store is published, has Wix Invoices V2 and Wix Payments installed, and is configured for GHS / Ghana.
- PRYNCE NEWS 24, PRYNCE BIBLE, PRYNCE SPORT and HOMEWORK by ACTIVE are published. Their current site context reports EUR and European locale/time-zone settings. Confirm the intended market and legal entity before changing these settings.
- Wix app installation does not prove merchant onboarding, payout account connection or successful payment collection.
- PRYNCE CINEMA's exact Wix site was not resolved by the connected site-name lookup. Do not assume its payment configuration or create a subscription product.
- Existing repositories contain project-specific preservation and release instructions. Follow the relevant repository's AGENTS.md and project source-of-truth before editing.

## 8. Brand and customer acquisition

Prioritise reachable Ghanaian customers and organisations:

- Individuals and households
- Barber shops, salons, beauty businesses and local retailers
- Schools, teachers, students and education providers
- Churches and community organisations
- SMEs, professional services and local manufacturers
- Corporate procurement, banks and telecoms
- Media, sports and entertainment rights holders
- African and international technology partners

Acquisition process:

1. Build a verified prospect list from public business directories, referrals and opt-in enquiries.
2. Segment by need and product fit.
3. Personalise outreach; do not mass-spam or misrepresent a relationship.
4. Offer a clear demonstration and a transparent price/package.
5. Record consent, contact source and opt-out.
6. Follow up on a reasonable schedule.
7. Track meetings, proposals, signed contracts and cleared payments separately.
8. Ask satisfied customers for referrals and permission to publish testimonials.

## 9. Partnership and referral programme

Prepare separate partner kits for technology, marketplace, education, media, sports and cinema.

Every partner arrangement must state scope, deliverables, term, territory, exclusivity (if any), fees, commission, tax treatment, data protection, intellectual property, termination and dispute process.

Referral commissions are agreed in writing and paid only on qualifying cleared revenue. Introducers must not claim to be employees or authorised agents unless formally appointed.

## 10. Contract and collection workflow

Lead → qualification → discovery → approved quote → proposal → negotiation → authorised approval → e-signature → invoice → verified deposit → delivery milestones → final invoice → reconciliation → renewal.

AI may draft, classify and remind. It must not autonomously accept commercial terms, sign for a person, change bank details, issue refunds or bind the company without authorised approval.

## 11. PRYNCE CINEMA free-awareness campaign

Public promise: browse the available cinema experience for free during the campaign. Clearly disclose any ads or sponsored placements. No subscription checkout or recurring billing during the free campaign. Any later paid offer requires a new explicit decision, clear pricing and customer consent before charging.

Promote only verified titles and lawful playback. Do not use unlicensed movie files, bypass DRM, or advertise unavailable streams.

## 12. First 30-day execution order

### Days 1–5: truth and readiness
- Inventory each live product, URL, owner, status, working features and current audience.
- Verify the legal entity name, registered address, contact details and merchant ownership.
- Audit all Wix currency, locale, invoice and payment settings.
- Inventory Supabase projects, schemas, RLS, existing payment tables and webhooks.
- Identify the canonical GitHub repository for each project.

### Days 6–10: commercial foundation
- Approve a product/service catalogue and price list.
- Prepare company profile, one-page portfolio, project-specific sales sheets and proposal templates.
- Establish CRM stages and lead ownership.
- Create invoice and contract approval procedures.
- Select the lowest-cost suitable CRM/automation/invoicing tools.

### Days 11–20: launch outreach
- Publish a verified ecosystem directory and customer enquiry path.
- Run consent-based outreach to local businesses, schools, SMEs and corporate prospects.
- Start demonstrations and sales meetings.
- Launch free Cinema awareness campaign.
- Recruit and register approved introducers.

### Days 21–30: close and reconcile
- Send proposals to qualified leads.
- Close initial paid service and sponsorship contracts.
- Activate merchant payment links only after account verification.
- Reconcile payments daily.
- Review lead conversion, collected revenue, costs and customer feedback.

## 13. Reporting

Daily: new leads, qualified leads, meetings, proposals, contracts, invoices, cleared payments, refunds and overdue balances.

Weekly: conversion by product, source and campaign; average deal size; pipeline age; recurring revenue; collection rate; partner performance.

Monthly: GHS and USD collected separately, fees, refunds, expenses, gross margin, net profit, retention and progress against targets.

## 14. Approval gates and blockers

Do not publish or connect payment destinations until the owner verifies:

- Legal contracting entity and registration details
- Exact registered/business address and GhanaPost GPS digital address
- Authorised business email and telephone
- Business-owned settlement bank account(s)
- Approved merchant provider(s) and currencies
- Products permitted to charge, and those that must remain free
- Tax/accounting treatment and authorised signatories

No passwords, one-time codes, private keys, bank credentials or card data should be sent in chat or committed to Git.

## 15. Definition of done

A project is commercially activated only when its public product and customer path are tested; its price/free status is clear; its enquiry and CRM flow works; its merchant account is verified; a test transaction and webhook are reconciled; its invoice and refund process is tested; and all live changes are verified.

A business is not declared profitable until collected revenue and actual costs support that conclusion.
