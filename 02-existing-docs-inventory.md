# 02 — Inventory of Existing Documentation

Everything a customer can currently read about how to use Endorse, and what kind of content it is.

**Key distinction**
- **Product information** explains *what* Endorse does and *why* to choose it (marketing pages, How It Works, pricing). It lives on the website and should **not** be repeated in the Help Centre.
- **Support documentation** explains *exactly how* to do a task, what to do when it goes wrong, and the rules/limits. **None exists today.**

---

## A. "How It Works" content (product information)

There isn't one How It Works page. There are **five separate 3-step summaries**:

| Location | Steps | Level of detail |
|---|---|---|
| Homepage `/#how-it-works` | Upload → Prepare → Send & sign | One sentence each |
| `/product/esign` | Upload → Add your signature → Download | One sentence each |
| `/product/send-for-signature` | Choose a document → Add your signers → Track and get notified | One sentence each |
| `/product/templates` | Pick a template → Fill in the blanks → Send for signature | One sentence each |
| `/product/invoices` | Add the details → List what you're charging → Send and track | One sentence each |

**Verdict:** Good for understanding the idea. Not enough to complete a task: no screen names, no button names, no screenshots, no "what happens next", no limits, no errors.
**Help Centre rule:** do not restate these steps. Articles should start where these stop ("Here's exactly how, click by click") and link back to the product page for the overview.

## B. FAQs (mixed: product info + light support)

| Location | Questions | Answers summary |
|---|---|---|
| **Homepage FAQ** (filter tabs: Legal & Security, Signing & Docs, Pricing & Billing) | 1. Are signatures legally binding? 2. How is my data secured? 3. Can I sign on phone/tablet? 4. Do recipients need an account? 5. What happens after my free documents? 6. Will I be charged automatically? 7. What file formats are supported? 8. What record is kept of each signature? | Clear, plain answers. Legal: yes for most everyday agreements; some documents (wills, land transfers) may need wet ink/notary. Free: 3 documents, then upgrade; signing others' documents is always free. Billing: 30 days, no auto-renewal, reminder email before expiry. Formats: PDF, DOC, DOCX; Word layout not preserved. |
| **eSign page FAQ** | What files can I sign? Does it work on my phone? Can I get other people to sign? How much does it cost? | Repeats homepage. |
| **Send for Signature FAQ** | Do signers need an account? Will I know when someone signs? Can I send to more than one person? What can I send? | Each person gets their own copy; email notification on signing. |
| **Templates FAQ** | Which templates are included? How do the blanks get filled in? Can I use my own wording? Are templates legal advice? | Placeholders explained briefly. |
| **Invoices FAQ** | Is it free? How do I send an invoice? Where are invoices saved? Can clients pay online? | **Browser-only storage**; no online payment. |

**Verdict:** These answer *pre-sales* questions well. The Help Centre should **link to** them for legal/security/pricing questions, and only go deeper where a customer needs to act (e.g. renewing a plan, fixing a WhatsApp code).

## C. Trust / legal content (product information)

| Location | Content |
|---|---|
| Homepage "Legally binding" section | Identity checks, compliance (ESIGN, UETA, eIDAS, NDPA), timestamped record, AES-256 storage |
| `/solutions/legal-compliance` | Most detailed: email vs WhatsApp identity checks, 6-digit code rules (5-min expiry, 5 attempts), signing record events, country-by-country legal frameworks |
| Blog | "Are Electronic Signatures Legal in Nigeria?", "Understanding eIDAS and ESIGN", "How We Protect Your Data" |

**Verdict:** Comprehensive. Help Centre should link here, not rewrite it.

## D. Developer documentation

`/api-docs` — API overview, auth, send, status, webhooks, Python examples. Separate audience; the Help Centre only needs a "For developers" link.

## E. Help Center page

`/help-center` — structure only, **zero content** (0 articles, 0 tutorials).

## F. In-app help text (🔍 seen in code)

Short helper lines inside the app, e.g. "Documents you've started but not finished. Your fields are saved as you work." and "This document was signed but hasn't been sealed with a hash yet." These are good raw material for article wording and should stay consistent with articles.

---

## What is already explained adequately (don't duplicate)

- What Endorse is and who it's for
- Legal validity of Endorse signatures (homepage FAQ + Legal page)
- Data security and encryption
- Plans, prices and what each includes
- That signing other people's documents is free
- That payments don't auto-renew
- Supported file types (at headline level)
- That WhatsApp signers don't need an account

## What is not explained anywhere

- Any click-by-click instructions with screen and button names
- The dashboard and what each section (Waiting on you / Waiting on others / Completed / Sent / Drafts) means
- What a signer sees and must do (email sign-in vs WhatsApp code)
- What "each signer gets their own copy" means in practice
- Audit trail, audit certificate and how to verify a document (the `/verify` page is invisible)
- File size limits (and the contradictions between them)
- How to renew, what happens when a plan ends, which payment provider is used
- Teams: creating a team, roles, invitations
- Custom branding, two-factor authentication, password change
- Template creation and custom placeholders in detail
- Invoice data-loss risk and how to back up invoices
- Any troubleshooting: undelivered WhatsApp messages, locked codes, wrong email address, failed uploads, payment problems
