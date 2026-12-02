# 01 — Endorse Website Audit

**Audited:** 2 December 2026 · **Site:** https://www.e-ndorse.online · **Method:** live browser review of every public page + reading on-screen text in the app's code for logged-in screens.

> **Access limitation.** No test account was available, so nothing behind the login was used. Logged-in features are marked 🔍 *Seen in code* (the wording exists in the live app, but the flow wasn't tested). Every 🔍 and ❓ item needs confirming with a test account before articles are written. See the legend in the README.

---

## 1. Summary — the 10 findings that matter most

1. **A Help Center page already exists, but it is an empty shell.** `/help-center` has a search bar, four category cards (Getting Started, Signatures & Documents, Account & Billing, Advanced Features), each showing "0 articles", and an empty "Featured Video Tutorials" section. *(screenshots: `help-center-top.jpg`, `help-center-empty-tutorials.jpg`)*
2. **It can only show YouTube videos, not written articles.** The page reads a Firestore collection named `tutorials` with four fields: `title`, `description`, `category`, `youtubeId`. The admin screen at `/admin/help` ("Tutorial Management — Post YouTube demos") only accepts a title, category, YouTube link and description. **Written help articles need developer work** — see `06-integration-recommendations.md`.
3. **The public document verification page is hidden.** `/verify` works ("Verify a signed document — enter the SHA-256 hash or scan the QR code on the audit certificate") but no menu, footer or page links to it. The homepage promises "an audit trail anyone can verify". *(screenshot: `verify-page.jpg`)*
4. **Invoices are stored only in the user's browser.** The Invoices page FAQ says so. Users who clear their browser or switch devices will lose invoices. This is the highest-risk support topic found.
5. **Upload limits contradict each other.** Homepage illustration: "PDF, Word, or JPG up to 25MB". Template upload (🔍): "PDF or Word (.doc, .docx), up to 600KB". FAQ: PDF and Word only (no JPG). Needs one confirmed answer.
6. **Word-file conversion messages contradict each other.** The FAQ and eSign page say converting Word to PDF "keeps the text but not the original layout". The File Conversion page says "We preserve your document formatting, images, and layout perfectly."
7. **Pricing vs in-app message.** The pricing section shows Pro at $8 per 30 days. The dashboard code (🔍) contains "Unlimited signing and sending, free for now." Customers need to know which applies.
8. **"Multiple signers" works differently from what users may expect.** Send for Signature says "each person gets their own copy to sign" and is tracked separately — not one document signed by everyone. This needs a clear article.
9. **Support promises are inconsistent.** Help Center: "Our support team is available 24/7". Homepage: "Email us and a person will reply." There is also a "Chat with us" widget.
10. **Some direct links fail.** Opening `https://www.e-ndorse.online/api-docs` directly returns a **404 page** (it works only when clicked from the footer). `/help-center` also returns a 404 status before redirecting. Help articles shared by email/WhatsApp must open reliably, so this must be fixed before launch.

---

## 2. Site map (verified)

| Area | URL | Status |
|---|---|---|
| Homepage (incl. How It Works, Features, Pricing, FAQ) | `/` | ✅ |
| eSign & Documents | `/product/esign` | ✅ |
| Send for Signature | `/product/send-for-signature` | ✅ |
| Templates | `/product/templates` | ✅ |
| Invoices | `/product/invoices` | ✅ |
| File Conversion (6 tools) | `/conversion` | ✅ usable without an account |
| Solutions: Sales & Ops / HR & Recruiting / Legal & Compliance | `/solutions/...` | ✅ marketing pages |
| Blog (8 posts) | `/blog` | ✅ |
| Help Center | `/help-center` | ✅ empty |
| API Documentation | `/api-docs` | ✅ (404 on direct load) |
| Verify a signed document | `/verify` | ✅ unlinked |
| Log in / Create account | `/auth` | ✅ |
| Privacy, Terms, Cookie Policy | `/privacy`, `/terms`, `/cookie-policy` | linked, not reviewed in depth |
| Dashboard, Invoices (app), Team, Settings, Payment | `/dashboard`, `/invoices`, `/team`, `/settings`, `/payment` | 🔍 login required |
| Signer pages | `/sign/:id`, `/sign/:id/verify` | 🔍 opened from an invitation |
| Admin (blog, help) | `/admin/blog`, `/admin/help` | 🔍 internal |

Footer also links to **Python SDK** (`github.com/endorse/python-sdk`) and **GitHub** (`github.com/endorse`). ❓ Your GitHub organisation is `endorse-wk`; please confirm these external links point to repositories you own.

---

## 3. Page-by-page audit

### 3.1 Homepage `/` ✅  *(screenshot: `homepage-hero.jpg`)*
- **Hero:** "eSign your agreements on one structured platform." CTA *Start signing free* → `/auth`. "3 free documents · No card required · Free for signers".
- **How It Works (3 steps):** 01 Upload (PDF or Word, from computer/phone or a saved template) · 02 Prepare (add signers by email or WhatsApp number; place signature, initials, date and text fields) · 03 Send & sign (links by email/WhatsApp; status moves from awaiting signature to signed; download completed copy).
- **Feature cards:** eSign documents, Send for signature, Templates, Invoices, File conversion, Teams ("Teams" → links to pricing; there is no Teams product page).
- **Signing:** draw, type in a handwriting style, or upload an image; initials, dates, names, text fields; no account needed for WhatsApp signers.
- **Tracking:** when sent and when each person signed; signed copy emailed on completion; one-click reminder.
- **Legal & security:** identity checks (email sign-in to the exact address; WhatsApp one-time code); ESIGN/UETA/eIDAS simple e-signatures; NDPA; timestamped record; TLS + AES-256 on Google Cloud. Also mentions "tamper-evident seal".
- **Pricing:** Free $0 (3 free documents, signatures, templates and invoices) · Pro $8 / 30 days (unlimited signing and sending, email + WhatsApp signers, status tracking) · Business $15 / 30 days (everything in Pro, team management, custom branding).
- **FAQ (8 questions)** — see `02-existing-docs-inventory.md`.
- **Support:** `support@e-ndorse.online`, "Chat with us" widget, cookie banner (Accept/Decline).

### 3.2 eSign & Documents `/product/esign` ✅
Steps: upload → add signature (draw / type / upload) and fields → download signed copy.
Verified feature claims: five handwriting styles; fields = initials, date signed, full name, email, company, job title, free text (drag and resize); **AI summary** (key points, parties, dates, amounts, things to watch, "not legal advice"); **search inside the document**; **comments pinned to a page**; print or download. FAQ: 4 questions.

### 3.3 Send for Signature `/product/send-for-signature` ✅
Steps: choose a document (PDF or template) → add signers (email or WhatsApp, optional personal note) → track, remind, download.
Claims: several signers, **each gets their own copy and status**; live status with search and filters; one-click reminder (resends invitation); copy the signing link or share it through your own email/WhatsApp. FAQ: 4 questions ("What can I send? Any PDF, or one of the templates").

### 3.4 Templates `/product/templates` ✅
Built-in: Mutual NDA, Services Agreement, Offer Letter. Save your own. Automatic placeholders: signer name and email, your name and organisation, today's date (e.g. `{{RECIPIENT_NAME}}`, `{{DATE}}`). Custom placeholders (e.g. `{{FEE}}`, `{{START_DATE}}`) become boxes to fill when sending. Templates go out through Send for Signature. FAQ: 4 questions (incl. "not legal advice").

### 3.5 Invoices `/product/invoices` ✅
Business name, tax ID, client, due date, line items, tax %, discount; **10 currencies** (NGN, KES, GHS, ZAR, USD, EUR, GBP, CAD, AUD, INR); PDF download; email the PDF; mark as paid; paid / pending / overdue (overdue is automatic after the due date); notes for payment instructions.
FAQ: free; **saved in the browser on the device you created them on**; **no online payment** — add bank details in notes.

### 3.6 File Conversion `/conversion` ✅ *(screenshot: `conversion-tools.jpg`)*
Word→PDF, PDF→Word, Image (JPG/PNG)→PDF, PDF→Image, Merge PDF, Protect PDF (password). "No registration required for basic tasks." Opening *Word to PDF* shows an upload box (".doc, .docx"). No size limit is stated. Claims formatting is preserved "perfectly" (contradicts FAQ).

### 3.7 Solutions pages ✅
Marketing stories. Useful verified detail from **Legal & Compliance**: WhatsApp codes are **6 digits, expire after 5 minutes, and lock after 5 wrong attempts**; someone opening an email link who isn't the invited address can't see the document; signing record shows *Sent* and *Signed* events; WhatsApp signers also show *delivered*, *read* and *opened*. HR page mentions "tax forms and handbook" as examples only.

### 3.8 Log in / Create account `/auth` ✅ *(screenshot: `login-page.jpg`)*
Log in: email, password ("at least 6 characters"), show password, Remember me, Forgot password, **Google**, **Apple**. Create account: full name, email, password, Google, Apple. Terms and Privacy agreement line.

### 3.9 Help Center `/help-center` ✅
Covered in Summary #1–2. Also: "Contact Support" and "Visit API Docs" buttons; search placeholder "Search for guides, videos…"; search only checks tutorial titles and descriptions.

### 3.10 API Documentation `/api-docs` ✅
Overview, v1.2.0; authentication with an API key "generated from the settings dashboard"; send document (base64 PDF + signers; signers get **email** links); retrieve status (`pending`, `viewed`, `signed`, `expired`); webhooks (e.g. `document.signed`).
❓ No API key section was found in the Settings screen's code. ❓ "expired" status is never explained to normal users. Out of scope for the customer Help Centre beyond a pointer.

### 3.11 Verify `/verify` ✅
Single input "Document hash" + *Verify*; 🔍 result messages include "No matching document". Linked from audit certificates (QR code), not from the website.

---

## 4. Logged-in product — what the app code shows (🔍 not tested)

| Screen | What the on-screen text shows |
|---|---|
| **Dashboard** | Tabs/sections: *Waiting on you*, *Waiting on others*, *Completed*, *Sent*, *Drafts* ("your fields are saved as you work"). *New Document*. Upload: "PDF, DOC, DOCX supported". After preparing: "Does anyone else need to sign? / No, just download". Notifications (mark all as read). *Business Center* (Send for Signature, Custom Branding). Actions: View audit trail, Delete document. Banner: "Unlimited signing and sending, free for now." |
| **Document editor** | Fields: Signature, Initial, **Stamp**, Date Signed, Full Name, First Name, Last Name, Email Address, Company, Title, Text. Tools: Summarize (AI), Search, View Pages, Comment, Zoom, Print, Download. Message: "This document has no searchable text (it may be a scanned image)." |
| **Signature creator** | Type (select style), Draw, Upload image; confirm name, initials and signature. |
| **Sent documents** | Columns: Document, Recipient, Status, Sent. Statuses: Awaiting signature, Signed. Actions: View, Copy signing link, Send reminder, Download signed PDF, Delete. Search by name, email or document. |
| **Adding signers** | Name; Send by Email or WhatsApp; email address or WhatsApp number; Remove. |
| **Audit trail** | Events: Sent, Opened, Signed, Delivered on WhatsApp, Read on WhatsApp, "WhatsApp message couldn't be delivered", Waiting for signature. **Audit certificate**: SHA-256 document hash, verification link, *Download certificate*. "This document was signed but hasn't been sealed with a hash yet." |
| **Templates** | Built-in 3; *New template*: Title, Category, Short description, Document, Fields, custom field (e.g. `PROJECT_NAME`). Upload "PDF or Word (.doc, .docx), up to 600KB". Template actions: Edit, Copy link, Share by email, Share on WhatsApp. |
| **Upgrade prompt** | "Upgrade to keep signing and sending. Your existing documents stay available either way. One payment covers 30 days. Nothing renews automatically." |
| **Checkout** | 30 days, no auto-renewal; payment option "In Africa" (Paystack) or "Anywhere else" (Stripe). |
| **Team** | Create a team (team name); Invite a teammate by email; Role: **Member** or **Admin**; list includes pending invitations. |
| **Settings** | Profile (photo JPEG/PNG up to 2MB, display name, workspace email); Change password; **Two-factor authentication** with an authenticator app (6-digit code); link to Team Management; **Custom branding** (logo PNG/JPEG up to 2MB, primary theme colour, live preview of the signer screen). |
| **Signer experience** | "Signature request", change signature, "Document Signed Successfully! The sender has been notified." WhatsApp: "Verify your WhatsApp number — so only you can open this document", 6-digit code, "Too many incorrect attempts. Ask the sender to send the invitation again." |
| **Invoices (app)** | Statuses incl. Draft; Total invoiced; search; Mark as paid, Email invoice (subject + message), Download PDF, Delete, **Delete all**; company logo and address. |

### Not found anywhere (do not document yet)
Signing order / sequential signing, document expiry settings for users, bulk send, deleting your account, downloading payment receipts, changing email address, cancelling an invitation after sending, declining to sign. ❓ Confirm whether any of these exist.
