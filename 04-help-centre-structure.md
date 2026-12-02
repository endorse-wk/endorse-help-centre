# 04 — Proposed Help Centre Structure

**For approval.** For each article, please mark **keep / merge / drop / rename** in the PR.

Rules followed:
- Only features verified on the live site (✅) or present in the live app's code (🔍) are included. 🔍 steps must be confirmed with a test account before writing.
- Articles do **not** repeat "How It Works" or the marketing FAQ. Where those already answer a question, the article links to them.
- Step lists below are the *outline* of each article, not final wording. Steps marked **[confirm]** need checking in the app.

## Category overview

| # | Category | Articles | Who it's for |
|---|---|---|---|
| 1 | Getting Started | 4 | New users |
| 2 | Account & Security | 4 | All users |
| 3 | Documents & Uploads | 6 | Senders |
| 4 | Signing Documents | 6 | Senders **and** signers |
| 5 | Sending for Signature | 7 | Senders |
| 6 | Templates | 4 | Senders |
| 7 | Teams & Branding (Business plan) | 4 | Business customers |
| 8 | Plans & Payments | 3 | Paying customers |
| 9 | Audit Trail & Verification | 4 | Senders, signers, third parties |
| 10 | Invoices | 3 | Freelancers / SMEs |
| 11 | File Conversion Tools | 3 | Anyone (no account needed) |
| 12 | Troubleshooting & Support | 10 | Everyone |
| | **Total** | **58** | |

> **Note on existing site categories.** The current Help Center has four categories (Getting Started, Signatures & Documents, Account & Billing, Advanced Features). Those are too broad for 58 articles and mix sender and signer tasks. The 12 above can be shown as **4 groups** on the landing page if you want to keep the current look: *Start here* (1, 2) · *Sign & send* (3, 4, 5, 6) · *Business & billing* (7, 8, 10) · *Trust & help* (9, 11, 12).

---

## 1. Getting Started

### GS-01 Create your Endorse account ✅
- **Helps the customer:** sign up with email, Google or Apple and reach the dashboard.
- **Why needed:** the sign-up page has no guidance; first step for every customer.
- **Steps:** Go to e-ndorse.online → *Get Started* · Choose *Google*, *Apple*, or fill in full name, email, password (at least 6 characters) · Click *Sign Up* · [confirm] any email verification step · Land on the dashboard.
- **Screenshots:** sign-up form; dashboard first view.
- **Related / troubleshooting:** "I signed up with Google, can I log in with email?" [confirm] · link AC-02, GS-02.

### GS-02 A quick tour of your dashboard 🔍
- **Helps:** understand where everything is.
- **Why:** dashboard sections (Waiting on you, Waiting on others, Completed, Sent, Drafts, Business Center) aren't explained anywhere.
- **Steps:** Annotated walkthrough of each section, *New Document*, notifications bell, Settings, Templates, Invoices, Team.
- **Screenshots:** full dashboard with numbered callouts; notifications panel.
- **Related:** DU-04 Drafts, SD-04 Tracking.

### GS-03 How your 3 free documents work ✅
- **Helps:** know what uses up a free document and what to do after.
- **Why:** FAQ states the rule but not how to check usage or what happens at the limit.
- **Steps:** What counts (signing and downloading your own, or sending one) · What doesn't (signing documents others send you) · [confirm] where to see how many are left · What you see when you reach the limit (upgrade prompt) · Your existing documents remain available.
- **Screenshots:** upgrade prompt.
- **Related:** BP-01. ❓ Must be reconciled with the in-app "Unlimited signing and sending, free for now" banner before publishing.

### GS-04 Your first document in 5 minutes ✅
- **Helps:** complete one real task end to end.
- **Why:** a single guided path reduces drop-off; links into deeper articles instead of repeating them.
- **Steps:** Upload (→DU-01) · Create signature (→ES-01) · Place fields (→ES-02) · Choose "just download" or "send to others" (→ES-03 / SD-01).
- **Screenshots:** one per stage (re-used from linked articles).
- **Related:** video tutorial candidate #1.

## 2. Account & Security

### AC-01 Update your profile and photo 🔍
- **Helps:** change display name and profile photo.
- **Steps:** Settings → *Profile Information* · Upload photo (JPEG or PNG, up to 2MB) · Edit display name · Save [confirm].
- **Screenshots:** Profile Details section.
- **Related:** ❓ changing your email address (not found).

### AC-02 Log in and reset your password ✅
- **Helps:** get back into the account.
- **Steps:** `/auth` → email + password, or Google/Apple · *Remember me* · *Forgot password?* → [confirm] reset email flow.
- **Screenshots:** login form; reset screen.
- **Related:** TS-09 "I can't log in".

### AC-03 Change your password 🔍
- **Steps:** Settings → *Security & 2FA* → current password, new password, confirm → save.
- **Screenshots:** Change Account Password panel.
- **Related:** ❓ accounts created with Google/Apple may not have a password [confirm].

### AC-04 Turn on two-factor authentication 🔍
- **Helps:** protect the account with an authenticator app.
- **Why:** security-conscious buyers (legal, HR) look for this; zero mention on the site.
- **Steps:** Settings → *Security & 2FA* → *Configure Authenticator App* · Scan code or type the setup key into an authenticator app · Enter the 6-digit code → *Verify & Activate 2FA* · [confirm] how to log in with 2FA / turn it off / lost phone.
- **Screenshots:** 2FA setup panel (blur the key).
- **Related:** TS-09.

## 3. Documents & Uploads

### DU-01 Upload a document ✅🔍
- **Steps:** Dashboard → *New Document* · Drag and drop or click to browse · Wait for upload · Editor opens.
- **Screenshots:** upload area; editor after upload.
- **Related:** DU-02, TS-05.

### DU-02 Supported files and size limits ✅❓
- **Helps:** avoid failed uploads.
- **Why:** three conflicting limits on the site (25MB / 600KB / unstated) and conflicting JPG support.
- **Content:** PDF, DOC, DOCX for signing · images only via File Conversion → PDF first [confirm] · **one confirmed size limit per area** (documents, templates, profile photo 2MB, logo 2MB).
- **Screenshots:** none needed (table).
- **Blocker:** product owner must confirm limits.

### DU-03 Uploading Word files: what changes ✅
- **Helps:** avoid layout surprises.
- **Content:** Word is converted to PDF; text is kept, layout may change · For exact formatting, save as PDF from Word first · Or use the Word→PDF tool (FC-01).
- **Screenshots:** before/after example (create a sample doc).
- **Blocker:** align wording with the Conversion page claim of "perfect" formatting.

### DU-04 Finish a document you started (Drafts) 🔍
- **Steps:** Dashboard → *Drafts* · Open the draft — fields are saved as you work · Continue or delete.
- **Screenshots:** Drafts list.

### DU-05 Find, download, print or delete a document 🔍
- **Steps:** Use the search box (name, email or document) and sections · *Download signed PDF* / *Print* · *Delete document* [confirm whether permanent and whether it affects signers].
- **Screenshots:** sent list with action menu.

### DU-06 Read faster: AI summary, search and comments ✅
- **Steps:** Open a document → *Summarize* (key points, parties, dates, amounts, obligations; *Regenerate*) · *Search* within the document · *Comment*: pin a note to a spot on a page.
- **Screenshots:** summary panel; comment pin.
- **Related:** "Search says no searchable text" → scanned image; AI summary is not legal advice; ❓ are comments visible to signers?

## 4. Signing Documents

### ES-01 Create your signature ✅
- **Steps:** In the editor, add a *Signature* field → *Type* (choose from styles), *Draw* (mouse/finger, *Clear*), or *Upload* an image → confirm name and initials → *Use this signature* · *Change Signature* later.
- **Screenshots:** each of the three tabs.
- **Related:** tips for uploading a clean signature image (white background).

### ES-02 Add signature and other fields to a document ✅🔍
- **Steps:** Field list: Signature, Initial, Stamp 🔍, Date Signed, Full Name, First/Last Name 🔍, Email Address, Company, Title, Text · Drag onto the page · Move and resize · Remove.
- **Screenshots:** field panel; a field being resized.
- **Related:** ❓ what "Stamp" does; ❓ assigning fields to specific signers.

### ES-03 Sign a document yourself ✅🔍
- **Steps:** Upload → place your signature and fields → *Finish Document* → "Does anyone else need to sign?" → *No, just download* → signed PDF downloads [confirm also saved in Completed].
- **Screenshots:** finish dialog.
- **Related:** uses 1 free document (GS-03).

### ES-04 Sign on your phone or tablet ✅
- **Content:** works in the mobile browser, no app · drawing with a finger · zoom and place fields · rotate for more space [confirm].
- **Screenshots:** mobile screenshots (iPhone + Android).

### ES-05 You've been asked to sign: email invitations ✅🔍  *(for signers)*
- **Helps:** a recipient complete signing.
- **Why:** signers are first-time users; the email sign-in requirement surprises people.
- **Steps:** Open the email → click the link → sign in or create a free account **with the same email address the invitation was sent to** → review → sign → "Document Signed Successfully! The sender has been notified." · Signing is free.
- **Screenshots:** invitation email; sign-in prompt; success screen.
- **Related:** TS-03 "It says I can't see this document".

### ES-06 You've been asked to sign: WhatsApp invitations ✅🔍  *(for signers)*
- **Steps:** Open the WhatsApp message → tap link → "Verify your WhatsApp number" → enter the 6-digit code (expires after 5 minutes) → sign. No account needed.
- **Screenshots:** WhatsApp message; code screen; success.
- **Related:** TS-02 locked after 5 wrong attempts.

## 5. Sending for Signature

### SD-01 Send a document for signature ✅🔍
- **Steps:** Upload or choose a template → *Invite others to sign* / *Send for Signature* → for each signer: name, *Email* or *WhatsApp*, address/number → optional personal note → place fields → send [confirm order of steps].
- **Screenshots:** add-signer form; confirmation.
- **Related:** SD-02, SD-03, requires Pro/Business after free documents.

### SD-02 Sending to more than one person ✅
- **Helps:** understand that **each person gets their own copy** with its own status and signed file.
- **Why:** most e-signature users expect one shared document; this difference will drive support tickets.
- **Content:** how it works · what you'll see in *Sent* · what you'll download · ❓ there is no signing order (confirm).
- **Screenshots:** a sent document with two signers, different statuses.

### SD-03 Email or WhatsApp: choosing how to send ✅
- **Content:** comparison table — account needed (email: yes, free; WhatsApp: no) · identity check (sign-in vs 6-digit code) · tracking (WhatsApp adds delivered/read) · ❓ number format/country code.

### SD-04 Track a document you've sent ✅🔍
- **Content:** *Waiting on others* and *Sent* · status meanings (Awaiting signature, Signed) · audit trail events (Sent, Opened, Signed, Delivered/Read on WhatsApp) · email when someone signs · search.
- **Screenshots:** sent list; document history.

### SD-05 Send a reminder ✅🔍
- **Steps:** *Sent* → document → *Send reminder* → invitation is re-sent.
- **Screenshots:** action menu. ❓ any limit on reminders.

### SD-06 Share a signing link yourself ✅🔍
- **Steps:** *Copy signing link* → paste into your own email/WhatsApp · The signer still has to verify (email sign-in or code).
- **Screenshots:** copy-link action.

### SD-07 What happens when a document is signed ✅🔍
- **Content:** you get an email with a link to the signed copy · status changes to Signed / moves to Completed · download signed PDF · audit certificate issued (→AV-02).

## 6. Templates

### TP-01 Send a ready-made template ✅
- **Steps:** Templates → Mutual NDA / Services Agreement / Offer Letter → fill in custom boxes → add signers → send · Templates are a starting point, not legal advice.
- **Screenshots:** template library; fill-in boxes.

### TP-02 Create your own template ✅🔍
- **Steps:** Templates → *New template* → title, category, short description → upload PDF/Word (🔍 up to 600KB) → add fields and custom fields → save · *Edit* later.
- **Screenshots:** New template form.

### TP-03 Use placeholders to fill in details automatically ✅
- **Content:** automatic placeholders (recipient name/email, your name/organisation, today's date — ❓ confirm exact tokens) · custom placeholders like `{{FEE}}` become boxes when sending.
- **Screenshots:** template text with placeholders; filled copy.

### TP-04 Share a template link 🔍❓
- **Steps:** *Copy link* / *Share by email* / *Share on WhatsApp* · ❓ what the recipient can do with it. **Write only after confirming.**

## 7. Teams & Branding (Business plan)

### TM-01 Create a team and invite teammates 🔍
- **Steps:** Team → *Create a team* (team name) → *Invite a teammate* (email, role) → invitation emailed → pending invitations listed.
- **Screenshots:** create-team form; invite dialog; members list.
- **Related:** ❓ how the invitee accepts; ❓ removing a member.

### TM-02 Member and Admin roles 🔍❓
- **Content:** what each role can do — **needs product confirmation**.

### TM-03 Share templates with your team ✅❓
- **Content:** pricing says templates are shared across the company — confirm how.

### TM-04 Add your logo and colours 🔍
- **Steps:** Settings → *Custom Branding* → upload logo (PNG/JPEG, up to 2MB, transparent background best) → pick primary colour → check live preview → save. Explain where branding appears (signer screen).
- **Screenshots:** branding panel with preview.

## 8. Plans & Payments

### BP-01 Upgrade to Pro or Business ✅🔍
- **Steps:** *Upgrade* (dashboard or prompt) → choose plan → checkout → pay "In Africa" (Paystack) or "Anywhere else" (Stripe) → back to dashboard.
- **Screenshots:** plan picker; checkout.
- **Links:** pricing section (don't repeat plan details).

### BP-02 Renew your plan ✅
- **Content:** each payment covers 30 days, nothing renews automatically · reminder email a few days before · [confirm] how to renew early and whether days stack.

### BP-03 What happens when your plan ends ✅
- **Content:** existing documents stay available · signing documents sent to you stays free · ❓ what happens to documents already out for signature, team members and branding.

## 9. Audit Trail & Verification

### AV-01 View a document's audit trail ✅🔍
- **Steps:** Document → *View audit trail* · How to read each event and timestamp.
- **Screenshots:** audit trail with events labelled.

### AV-02 Download the audit certificate 🔍
- **Content:** what it is (SHA-256 document hash, verification link, QR code) · *Download certificate* · why it may say "signed but hasn't been sealed with a hash yet" [confirm how long sealing takes].
- **Screenshots:** certificate panel; sample certificate PDF.

### AV-03 Check that a signed document is genuine ✅
- **Helps:** anyone (e.g. a client, bank, court) confirm a document came from Endorse unchanged.
- **Steps:** Scan the QR code on the audit certificate, or go to `e-ndorse.online/verify` → paste the document hash → *Verify* → read the result ("No matching document" means…).
- **Screenshots:** `/verify` page; a successful result.

### AV-04 Are Endorse signatures legally binding? ✅
- **Short article, links out** to the homepage FAQ and Legal & Compliance page. Exists so it's findable from Help Centre search.

## 10. Invoices

### IN-01 Create and send an invoice ✅🔍
- **Steps:** Invoices → *New Invoice* → your business (name, tax ID, logo, address) → client (name, email, address) → due date, currency (10 options) → line items → tax %, discount → notes (bank details) → *Save invoice* → *Preview* → *Send Invoice* (subject, message) or *Download PDF*.
- **Screenshots:** invoice form; preview; send dialog.

### IN-02 Track paid, pending and overdue invoices ✅
- **Content:** statuses incl. Draft; overdue is automatic after the due date; *Mark as paid*; totals; search. No online payment — clients pay you directly.

### IN-03 Where your invoices are saved (and how not to lose them) ✅
- **Priority: critical.** Invoices live only in the browser on the device you made them on. Clearing browser data, private windows, or switching device/browser means you won't see them. Download a PDF of every invoice. ❓ Do invoices sync for logged-in users? Confirm before publishing.

## 11. File Conversion Tools

### FC-01 Convert a file (Word, PDF, images) ✅
- **Steps:** `/conversion` → choose tool → drag and drop or click to upload → download result. No account needed for basic tasks.
- **Screenshots:** tools grid; upload screen.

### FC-02 Merge PDFs ✅
- **Steps:** Merge PDF → add files → [confirm] reorder → merge → download.

### FC-03 Password-protect a PDF ✅
- **Steps:** Protect PDF → upload → set password → download · [confirm] Endorse can't recover a lost password.

## 12. Troubleshooting & Support

| ID | Title | Covers | Basis |
|---|---|---|---|
| TS-01 | My signer didn't receive the invitation | spam folder, wrong address, resend reminder, copy link | ✅ |
| TS-02 | "Too many incorrect attempts" on a WhatsApp code | 5-attempt lock, 5-minute expiry, sender must send again | ✅🔍 |
| TS-03 | "WhatsApp message couldn't be delivered" | number format, WhatsApp not installed, switch to email | 🔍 |
| TS-04 | Signer says they can't see the document | signed in with a different email than the one invited | ✅ |
| TS-05 | My upload failed | file type, size limit, scanned/locked PDFs | ❓ needs limits |
| TS-06 | My Word document looks different after upload | conversion, save as PDF first | ✅ |
| TS-07 | I can't find a document | sections, search, drafts, deleted | 🔍 |
| TS-08 | My payment didn't go through | Paystack vs Stripe, card issues, contact support | 🔍❓ |
| TS-09 | I can't log in | wrong method (Google/Apple/email), reset password, 2FA | ✅🔍 |
| TS-10 | Contact Endorse support | email `support@e-ndorse.online`, chat widget, what to include, honest response times | ✅ |

Each troubleshooting article uses the same layout: **Symptom → Why it happens → Fix (numbered) → Still stuck? Contact support.**

---

## Deliberately excluded (not verified as Endorse features)

Signing order, document expiry settings, bulk send, decline-to-sign, delete account, change email, payment receipts, API key management in Settings, online invoice payment (confirmed *not* available). Add them only once confirmed.

## Open questions for the product owner (blockers)

1. What are the real file size limits (documents, templates, conversion)? Are JPGs accepted for signing?
2. Is signing/sending currently free ("free for now") or $8/30 days?
3. What exactly can Member vs Admin do? How are templates shared in a team?
4. What does the **Stamp** field do?
5. Are invoices really browser-only for logged-in users?
6. How long until a signed document is "sealed" with a hash?
7. Is deleting a document permanent, and does it affect signers' copies?
8. Do documents expire (the API lists an `expired` status)?
9. Is support really 24/7? What response time can be promised?
10. Do `github.com/endorse` and `github.com/endorse/python-sdk` belong to Endorse?
