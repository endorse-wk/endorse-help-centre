# 06 — Help Centre Experience & Integration Recommendations

## 1. What exists today (verified 2 Dec 2026)

| Piece | Current state |
|---|---|
| Page | `/help-center`: hero "How can we help?", search box, 4 category cards, "Featured Video Tutorials", "Still need help?" box |
| Data | Firestore collection **`tutorials`** in project `endorse-app`, ordered by `createdAt` |
| Fields | `title`, `description`, `category`, `youtubeId` |
| Admin | `/admin/help` "Tutorial Management": add a YouTube link, title, category, description |
| Categories | Fixed list in code: Getting Started, Signatures & Documents, Account & Billing, Advanced Features |
| Search | Filters tutorials by title/description only |
| Article pages | **None.** No written content type, no per-article URL |
| Direct links | `/help-center` returns 404 first, then redirects; `/api-docs` gives a hard 404 when opened directly |

**So the shell, search box and admin screen are a good start, but written articles need a new content type and article pages.**

## 2. Recommended customer experience

**Landing page `/help-center`**
- Keep the hero and search box. Search should cover **articles and videos**, show results as you type, and match synonyms (e.g. "signature", "sign", "e-sign").
- Below search: **12 category cards** (or the 4 groups described in `04`), each with an icon, one-line description and article count.
- "Popular articles" (the Priority 1 list) and "Featured videos" rows.
- Two clear audience entry points: **"I'm sending documents"** and **"Someone sent me a document to sign"**. Signers are first-time visitors and shouldn't have to dig.

**Category page `/help-center/{category}`**
- Article list grouped by subcategory, with a one-line summary for each.

**Article page `/help-center/{category}/{slug}`**
- Breadcrumb · title · "Last updated" date · short "What you'll do" intro · numbered steps with screenshots · optional embedded video · "Troubleshooting" box · **Related articles** (3–5) · **"Was this helpful? 👍 👎"** · "Still need help? Contact support" (email + chat).
- Plan badge on articles that need Pro or Business (e.g. "Business plan").

**Contact support**
- Every article ends with the same block: `support@e-ndorse.online` + the existing "Chat with us" widget.
- Replace "available 24/7" with a promise you can keep (e.g. "We reply within one business day") — currently contradicts the homepage.

**Contextual links inside the product** (low effort, high impact)
- WhatsApp signer code screen → TS-02. Upload box → DU-02. Upgrade prompt → GS-03/BP-01. Audit certificate → AV-03. Invoices page → IN-03 (as a visible warning).

**Link the hidden pages**
- Add **Verify a document** (`/verify`) to the footer and the Help Centre.
- Add **Help Center** to the *Resources* menu in the header (it's currently footer-only).

## 3. How the content gets from GitHub into the product

### Recommended: Markdown in this repo → imported into Firestore

Keeps the team's existing Firestore + admin setup, while writers work in GitHub with pull-request review.

1. **Writers** add one Markdown file per article in `content/help/{category}/{slug}.md` with frontmatter:
   ```markdown
   ---
   title: Send a document for signature
   slug: send-a-document-for-signature
   category: sending-for-signature
   summary: Invite one or more people to sign by email or WhatsApp.
   order: 1
   plan: pro            # free | pro | business
   related: [sending-to-more-than-one-person, track-a-document]
   youtubeId:           # optional
   last_verified: 2026-12-02
   status: published    # draft | published
   ---
   ```
   Screenshots go in `content/help/images/{slug}/`.
2. **Developers** add a Firestore collection `helpArticles` with the same fields plus `body` (Markdown), and a small script/GitHub Action that, when a PR is merged to `main`, uploads images to Firebase Storage and upserts each article into `helpArticles`.
3. **Front end:** add routes `/help-center/:category` and `/help-center/:category/:slug`, render Markdown, extend search to `helpArticles`, replace the hard-coded category list.
4. **Admin:** optionally extend `/admin/help` to edit articles for quick fixes (GitHub stays the source of truth, otherwise edits get overwritten on the next import).

### Alternative: bundle Markdown into the website build
Simpler (no import script), but every article change needs a site deploy and non-developers can't make quick fixes in admin. Fine if releases are frequent.

### Must-fix technical items before launch
- **Direct links must work:** configure the host's SPA rewrites so `/help-center/...` and `/api-docs` return the app (200), not 404. Articles will be shared by link in emails and WhatsApp.
- **Search engines:** the site is client-rendered; Google currently sees only the page title. Pre-render or server-render help articles and give each a unique title and description, so customers can find answers via Google.
- Keep the existing `tutorials` collection working, or migrate videos into `helpArticles` via the `youtubeId` field.

## 4. Workflow in GitHub

| Step | Where |
|---|---|
| Plan approval | This PR (`docs/help-centre/planning/`) |
| One issue per approved article, labelled `P1/P2/P3` + category | GitHub Issues + Projects board |
| Writer drafts article on a branch → PR → review → merge | `content/help/` |
| Merge triggers import to Firestore | GitHub Action (developer task) |
| Quarterly review using `last_verified` dates | Issue reminder |

## 5. Website fixes found during the audit (not Help Centre content, but they cause support load)

1. Unify the upload size limit and JPG support statements (homepage illustration vs template editor vs FAQ).
2. Align the Word conversion message ("layout not kept" vs "preserve formatting perfectly").
3. Clarify "Unlimited signing and sending, free for now" vs the $8 Pro price.
4. Replace "24/7" support claim or confirm it.
5. Link `/verify` publicly.
6. Confirm footer GitHub/Python SDK links point to Endorse-owned repositories.
7. API docs say API keys are generated in Settings — no such section was found in the Settings screen.
