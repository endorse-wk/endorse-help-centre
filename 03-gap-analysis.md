# 03 — Documentation Gap Analysis

Article IDs refer to `04-help-centre-structure.md`. Status: ✅ verified on public site · 🔍 seen in app code, not tested · ❓ unverified.

| Website page / feature | Existing explanation | Missing information | Recommended help article(s) |
|---|---|---|---|
| **Sign up / log in** `/auth` ✅ | None (form only) | Google vs Apple vs email; password rules (min 6 chars); what happens after sign-up; ❓ email verification step | GS-01 Create your Endorse account · AC-02 Log in and reset your password |
| **Dashboard** 🔍 | None | Meaning of *Waiting on you / Waiting on others / Completed / Sent / Drafts*; where things are; notifications | GS-02 A quick tour of your dashboard |
| **Free plan** ✅ | Homepage FAQ: 3 free documents | What counts as "a document"; how to see how many are left (❓); what happens to documents after | GS-03 How your 3 free documents work |
| **Upload a document** ✅/🔍 | One line in How It Works | Step-by-step; drag-and-drop vs browse; **file size limit (25MB vs 600KB contradiction)**; JPG support (contradiction) | DU-01 Upload a document · DU-02 Supported files and size limits |
| **Word files** ✅ | FAQ: layout not kept | When to convert to PDF first; how to use the converter; contradiction with Conversion page | DU-03 Uploading Word files: what changes |
| **Drafts** 🔍 | None | That fields auto-save; how to resume; how to delete | DU-04 Finish a document you started (Drafts) |
| **Find / download / print / delete** 🔍 | Brief marketing lines | Search, filters, delete is permanent? (❓) | DU-05 Find, download, print or delete a document |
| **AI summary, search, comments** ✅ | eSign page feature tiles | How to open them; scanned PDFs can't be searched; comments visible to whom? (❓) | DU-06 Read faster: AI summary, search and comments |
| **Create a signature** ✅ | Homepage + eSign page list the 3 methods | How to draw/type/upload; choosing a style; changing it later; image tips | ES-01 Create your signature |
| **Place fields** ✅/🔍 | "Place signature, initials, date and text fields" | Full field list (incl. **Stamp**, First/Last name 🔍); move/resize; required fields (❓) | ES-02 Add signature and other fields to a document |
| **Sign your own document** ✅ | 3-step summary | Full flow incl. "No, just download"; where the signed file goes | ES-03 Sign a document yourself |
| **Signing on mobile** ✅ | FAQ: yes, in browser | Tips for drawing with a finger, placing fields on small screens | ES-04 Sign on your phone or tablet |
| **Signer experience — email** ✅/🔍 | "Email signers sign in with the exact address" | What the signer receives; must sign in/create free account; what happens with a different email | ES-05 You've been asked to sign: email invitations |
| **Signer experience — WhatsApp** ✅/🔍 | Code rules on Legal page | Step-by-step; code expiry (5 min) and lockout (5 attempts) in plain words | ES-06 You've been asked to sign: WhatsApp invitations |
| **Send for signature** ✅/🔍 | 3-step summary | Step-by-step: add signers, name, email/WhatsApp, personal note, send | SD-01 Send a document for signature |
| **Multiple signers** ✅ | "Each gets their own copy" | What that means (separate copies, separate status, separate signed files); ❓ no signing order | SD-02 Sending to more than one person |
| **Email vs WhatsApp** ✅ | Feature lists | When to use which; account requirement; number format (❓ country code) | SD-03 Email or WhatsApp: choosing how to send |
| **Track status** ✅/🔍 | "See who has signed" | Status meanings; WhatsApp delivered/read; notifications | SD-04 Track a document you've sent |
| **Reminders** ✅/🔍 | "One click" | Where the button is; what the signer receives; ❓ limits | SD-05 Send a reminder |
| **Copy signing link** ✅/🔍 | "Copy the signing link" | When to use it; signer still has to verify identity | SD-06 Share a signing link yourself |
| **Completion** ✅ | "Signed copy emailed" | Who gets the copy; where to download; audit certificate | SD-07 What happens when a document is signed |
| **Templates — built-in** ✅ | Templates page | How to start from one; filling blanks; "not legal advice" | TP-01 Send a ready-made template |
| **Templates — your own** ✅/🔍 | One line | Create, title/category/description, upload (600KB 🔍), edit | TP-02 Create your own template |
| **Placeholders** ✅ | Templates FAQ (brief) | Full list of automatic placeholders (❓ exact list), custom placeholder syntax | TP-03 Use placeholders to fill in details automatically |
| **Share a template** 🔍 | None | Copy link, share by email/WhatsApp — ❓ what the recipient sees | TP-04 Share a template link *(pending confirmation)* |
| **Teams** 🔍 | "Bring your team onto the Business plan" — links to pricing only | Create team; invite; Member vs Admin; accepting invites; shared templates | TM-01 Create a team and invite teammates · TM-02 Member and Admin roles · TM-03 Share templates with your team |
| **Custom branding** 🔍 | Pricing bullet | Logo (PNG/JPEG ≤2MB), theme colour, where it appears | TM-04 Add your logo and colours |
| **Profile & password** 🔍 | None | Photo (≤2MB), display name, change password | AC-01 Update your profile · AC-03 Change your password |
| **Two-factor authentication** 🔍 | None | Setting up with an authenticator app | AC-04 Turn on two-factor authentication |
| **Plans & upgrade** ✅/🔍 | Pricing + FAQ | How to upgrade; Paystack vs Stripe; **"free for now" banner vs $8 price** | BP-01 Upgrade to Pro or Business |
| **Renewal / expiry** ✅ | FAQ: no auto-renew, reminder email | How to renew; what still works after expiry | BP-02 Renew your plan · BP-03 What happens when your plan ends |
| **Payment problems** ❓ | None | Failed payment, currency, receipts (❓) | TS-08 My payment didn't go through |
| **Audit trail** ✅/🔍 | Homepage + Legal page | Where to find it; reading each event | AV-01 View a document's audit trail |
| **Audit certificate** 🔍 | Not mentioned on the site | What it is; download; SHA-256 hash; QR; "not sealed yet" | AV-02 Download the audit certificate |
| **Verify a document** ✅ (unlinked) | Not linked anywhere | How anyone can verify via `/verify` | AV-03 Check that a signed document is genuine |
| **Legal validity** ✅ | Homepage FAQ, Legal page, blog | — (adequate) | Link only: AV-04 Are Endorse signatures legally binding? (short, links out) |
| **Invoices** ✅/🔍 | Invoices product page | Step-by-step create/send/mark paid; **browser-only storage risk**; currencies | IN-01 Create and send an invoice · IN-02 Track paid, pending and overdue invoices · IN-03 Where your invoices are saved (and how not to lose them) |
| **File conversion** ✅ | Conversion page tiles | Step-by-step; limits (❓); merge order; protect PDF password not recoverable (❓) | FC-01 Convert a file · FC-02 Merge PDFs · FC-03 Password-protect a PDF |
| **Help Center** ✅ | Empty | — | (See 06 integration) |
| **Support** ✅ | Email + chat widget; "24/7" claim | Response times, which channel for what | TS-10 Contact Endorse support |
| **API** ✅ | `/api-docs` | API key location contradicts Settings (❓) | Link only from Help Centre footer |
| **Troubleshooting** | None | Not delivered, locked code, wrong email, upload fails, layout changed, can't find doc | TS-01 – TS-09 |
