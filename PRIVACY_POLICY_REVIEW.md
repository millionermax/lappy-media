# Privacy Policy Review — Lappy Media

**Reviewed:** 31 December 2026  
**Policy page:** `/privacy-policy` (`privacy-policy.html`)  
**Date shown on policy:** Last updated and effective 31 December 2026  
**Repository:** `millionermax/lappy-media` (baseline commit `80e9f0f`, reviewed before this change)  
**Public URL:** https://lappy-media.vercel.app/privacy-policy

This file records what was verified before publishing the Privacy Policy, what the page states, and what still needs the owner's confirmation. It is an internal working note, not a public document and not legal advice.

---

## 1. What was inspected

- `index.html` — full page structure, `<head>` metadata, header and mobile drawer, project enquiry form, footer, service dialog, and every `<script>`, `<link>`, `<iframe>`, image and outbound link.
- `script.js` — all interactions: header state, mobile drawer, scroll reveals, service filters, service dialog, approach tabs, FAQ accordion and the contact form handler.
- `styles.css` — design tokens, typography, header/footer styles and responsive breakpoints (used as the basis for the new page's styles).
- `assets/` — logos, images and the three self-hosted `.woff2` fonts.
- `README.md` — stack, local run instructions and Vercel deployment note.
- Repository file list and `.gitignore` — no `package.json`, build step, environment files, API routes, server code, `vercel.json` or other configuration existed before this change.
- Live deployment headers/HTML at `https://lappy-media.vercel.app/` and Vercel CLI project metadata for the `lappy-media` project (not the separate `lappymedia` project).

No secrets or environment values were exposed or added.

---

## 2. Practices verified from the codebase

| Area | Evidence in the codebase | Conclusion used in the policy |
|---|---|---|
| Framework / architecture | Static `index.html` + `styles.css` + `script.js` + `assets/`; no `package.json`, no framework, no build step. | Static website; no server-side application or database. |
| Hosting | `README.md`: "Deployed on Vercel as a static site". Live site is `lappy-media.vercel.app`; Vercel CLI shows project `lappy-media`. | Vercel is named as the hosting provider, with "may process technical information… such as IP address, browser and device information, requested page, timestamps and server-log data" for hosting, security and reliability. |
| Contact form fields | `index.html` `#contactForm`: name (required), work email (required), company or brand, service (required), monthly budget, project message (required). | Listed in section 04 as the details included in the email brief. |
| Contact form behaviour | `script.js`: validates fields, builds a `mailto:hello@lappymedia.com?subject=…&body=…` URL and sets `window.location.href = mailto`. No `fetch`, `XMLHttpRequest`, `action`, `method`, `FormData` or `navigator.sendBeacon`. | The form opens the visitor's email app; nothing is submitted to or stored on the Website. |
| "Nothing is stored" notice | `index.html` form note: "This opens your email app with the brief ready to send. Nothing is stored on this site." Matches `script.js`. | Quoted in a callout in section 04 and confirmed accurate. |
| Analytics / advertising tags | Only script elements are the inline `document.documentElement.classList.add('js')` and the local `script.js`. No Google Analytics, Google Tag Manager, Meta Pixel, Vercel Analytics/Speed Insights script, or other tracker. | Policy states these are not currently used on the Website. |
| Cookies / browser storage | No `document.cookie`, `localStorage`, `sessionStorage`, `indexedDB` or storage-related code in `script.js` / `index.html`. | Policy states the Website does not currently set cookies or use browser storage. |
| Embedded third-party content | No `<iframe>`, external form embeds, chat widgets, maps, videos or social embeds. All images, fonts, CSS and JS are local files. | Policy states no embedded third-party forms/widgets/trackers on the Website. |
| Fonts / assets | Self-hosted woff2 files under `assets/fonts/`; all `src`/`url()` references are local (plus one inline data-URI noise texture in CSS). | Policy states fonts, images, styles and scripts are served from the Website's own files. |
| Outbound links | Footer social icons link to `instagram.com`, `linkedin.com`, `x.com`, `youtube.com` (platform homepages) and `deerflow.tech`. Header/footer use in-page anchors. | Policy describes these as ordinary links that do not embed platforms or place their trackers on the Website. |
| Contact email | `hello@lappymedia.com` used throughout `index.html`, `script.js` and `README.md`/brand details. | Used as the single privacy contact; no other contact details invented. |
| Brand and services | Homepage and service dialog list the services named in the brief and the tagline "Build. Grow. Scale." | Section 02 and the policy intro use these facts. |
| CRM / WhatsApp API / Meta integration | No code, SDK, webhook, environment variable or mention in the repository. | Policy does not claim any CRM, database or software stores WhatsApp conversations. Meta Instant Forms and WhatsApp are described as channels, with platform processing attributed to Meta/WhatsApp. |
| Legal identity | No registered company name, registration number, GSTIN, office address, phone number or privacy officer appears anywhere in the repository. | Deliberately omitted from the policy; nothing invented. |

---

## 3. Third-party services detected

### Detected or confirmed in the codebase / by the brief

| Service | Where it comes from | How the policy treats it |
|---|---|---|
| **Vercel** | `README.md` states Vercel static hosting; live domain is a Vercel project; `vercel.json` added only for clean URLs. | Named as hosting provider; links to https://vercel.com/legal/privacy-policy (redirects to Vercel's privacy notice). Uses qualified "may process technical information… such as" wording. |
| **Meta Platforms (Facebook / Instagram, Meta Instant Forms)** | Stated in the brief as the planned lead-generation channel; no Meta code exists on the Website. | Named in sections 05, 08 and 09; links to https://www.facebook.com/privacy/policy/. States Meta processes form information under its own terms and that Lappy Media does not control every aspect of Meta's processing. |
| **WhatsApp (Meta group)** | Stated in the brief as the optional follow-up channel; no WhatsApp integration exists on the Website. | Named in sections 06, 08 and 09; links to https://www.whatsapp.com/legal/privacy-policy. Does not claim any particular storage system or CRM. |

### Mentioned only as an unnamed category

| Category | Reason |
|---|---|
| **Email services** | The Website hands off to the visitor's own email app and Lappy Media receives mail at `hello@lappymedia.com`. The actual email provider (for example Google Workspace, Zoho or Microsoft 365) is not visible in the repository and is **not** named in the policy. |

### Outbound links only (no processing on the Website observed)

- Instagram, LinkedIn, X and YouTube (footer social icons point to platform homepages, not confirmed Lappy Media profiles).
- Deerflow (`https://deerflow.tech`) — footer credit link.
- External policy links inside the Privacy Policy: Vercel, Meta and WhatsApp privacy policies.

### Explicitly NOT detected

- Google Analytics, Google Tag Manager, Google Ads tags, Meta Pixel or Conversions API, TikTok/LinkedIn pixels.
- Cookies, localStorage/sessionStorage, fingerprinting or consent-management scripts.
- External form services (Typeform, Tally, Google Forms, HubSpot, etc.), chat widgets, newsletter tools or marketing automation.
- Embedded third-party content or iframes.
- Any CRM, helpdesk, dialler, lead-routing or WhatsApp Business API integration.
- Vercel Analytics or Speed Insights (not present in the repository; see section 6 for dashboard confirmation).

---

## 4. Statements included in the published policy

| # | Section | Key statements | Basis |
|---|---|---|---|
| 01 | Privacy Policy – Introduction | Scope covers the Website, Meta Instant Forms (Meta Lead Ads) and WhatsApp; Meta/WhatsApp process data under their own terms; not legal advice. | Brief + codebase |
| 02 | Who We Are | Lappy Media, full-stack digital growth studio; tagline; list of services; Data Fiduciary role described generally; contact email. | Homepage / brief |
| 03 | Information We Collect | Three collection channels; categories of data: identity/contact, business details, enquiry details, communication content, technical data. | Brief + form fields in code |
| 04 | Information Collected Through Our Website | Form fields; mailto behaviour; "Nothing is stored on this site" verified and quoted; email received in Lappy Media's mailbox; Vercel hosting logs with qualified wording; no analytics/pixels/widgets. | `index.html`, `script.js`, `README.md` |
| 05 | Information Collected Through Meta Instant Forms | Potential fields (name, phone, email if provided, company/factory name, business type, manufacturing/business stage, website requirement, project info); exact fields depend on the form; purposes; Meta processes under its own policy. | Brief; no code integration claimed |
| 06 | Information Shared Through WhatsApp | Optional continuation; phone number/profile info, messages, business/product info, catalogues/documents/photos/files; WhatsApp/Meta process under own terms; use limited to responding and providing services. | Brief; no CRM/storage claim |
| 07 | How We Use Your Information | Responding, understanding requirements, contacting by phone/email/WhatsApp, proposals, records, Website operation/security, legal compliance, consent-based communication. | Brief + neutral wording |
| 08 | How We Share Information | Service providers (hosting, email), Meta/WhatsApp, professional advisers, legal requirements, with consent. No "never sold" claim. | Neutral categories; no unnamed partners invented |
| 09 | Third-Party Platforms and Services | Vercel, Meta, WhatsApp, email services; outbound social/credit links; no Google Analytics/GTM/Meta Pixel currently. | Codebase + brief |
| 10 | Cookies, Analytics and Similar Technologies | No cookies/browser storage/analytics/trackers currently; Vercel may keep standard logs; future changes will update the policy and add consent where required. | Codebase audit |
| 11 | Data Retention | Retained only as long as reasonably necessary for the stated purposes, legal obligations and legitimate record-keeping; different retention for enquiries vs client projects; deletion/anonymisation when no longer needed, subject to law. | Brief's required limited wording; no specific period invented |
| 12 | Data Security | Reasonable technical and organisational measures; access limited to people who need it; no absolute-security guarantee; where data actually resides (email, Meta, WhatsApp systems and business records). | Neutral wording only; no certifications/encryption guarantees claimed |
| 13 | Your Privacy Rights and Choices | Accurate DPDP status as of 31 December 2026 (see section 5 below); rights of access, correction and erasure, grievance redressal, and nomination described as applying when provisions take effect; requests accepted at `hello@lappymedia.com` in the meantime. | Official MeitY / eGazette / PIB sources |
| 14 | Withdrawal of Consent and Data-Deletion Requests | How to withdraw consent; deletion requests subject to legal/record-keeping obligations; identity verification; complaints first to `hello@lappymedia.com`. No automatic-deletion or guaranteed-deletion promise. | Brief + neutral wording |
| 15 | External Websites and Third-Party Privacy Policies | Outbound links leave the Website and are subject to third-party policies; Lappy Media is not responsible for third parties it does not control. | Codebase + brief |
| 16 | Children's Privacy | Services intended for businesses and people aged 18+; no knowing collection of children's data; child defined as under 18 under the DPDP Act; contact route for deletion. | Brief + DPDP Act |
| 17 | Changes to This Privacy Policy | Updates will revise the "Last updated" date and be published at `/privacy-policy`; prominent notice for significant changes. | Brief |
| 18 | Contact Us | `hello@lappymedia.com` for questions, requests and complaints; reasonable response time. | Brief + verified email |

**Bottom contact band** repeats `hello@lappymedia.com` as a mailto button and links back to the homepage.

---

## 5. India DPDP Act 2023 and DPDP Rules 2025 — status used in the policy

Researched on 31 December 2026 from official sources:

- **Digital Personal Data Protection Act, 2023 (Act No. 22 of 2023)** — received the President's assent on **11 August 2023**.
- **Digital Personal Data Protection Rules, 2025** — notified by MeitY as **G.S.R. 846(E)** dated **13 November 2025** (MeitY's document library lists the uploaded PDF as 14 November 2025; the gazette date is 13 November 2025). Corrigendum **G.S.R. 892(E)** dated 10 December 2025 changed "of this Gazette" to "in the Official Gazette" in Rule 1; the dates were unchanged.
- **Commencement notification G.S.R. 843(E)** dated 13 November 2025 appoints three dates for the Act, and Rule 1 of the Rules mirrors them:
  - **13 November 2025 — in force:** Act s. 1(2), s. 2, ss. 18–26, 35, 38–43, 44(1) and 44(3); Rules 1, 2 and 17–21.
  - **13 November 2026 — in force:** Act s. 6(9) and s. 27(1)(d); Rule 4 (Consent Managers).
  - **13 May 2027 — notified to take effect:** Act ss. 3–5, 6(1)–(8) and 6(10), 7–17, 27 (except 27(1)(d)), 28–34, 36, 37 and 44(2); Rules 3, 5–16, 22 and 23. These include the core duties of Data Fiduciaries and the rights of Data Principals (access, correction and erasure, grievance redressal, nomination).

The policy's section 13 callout reflects this phased position and does **not** claim that all provisions are already in force. The policy also does not claim that it independently guarantees legal compliance or certification.

Official references:

- MeitY — DPDP Rules 2025 page: https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa
- Gazette notification G.S.R. 843(E) (commencement): https://egazette.gov.in/WriteReadData/2025/267647.pdf
- Gazette notification G.S.R. 846(E) (Rules): https://egazette.gov.in/WriteReadData/2025/267650.pdf
- PIB release — "Government notifies DPDP Rules to empower citizens and protect privacy": https://www.pib.gov.in/Pressreleaseshare.aspx?PRID=2190014
- MeitY — Digital Personal Data Protection Rules, 2025 (PDF): https://meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf

If a later gazette notification changes the commencement dates (for example, accelerates them), section 13's callout and the "Last updated" date must be revised.

---

## 6. Business details that still require owner confirmation

None of the following could be verified from the codebase. The published policy uses neutral wording for them; confirm each before relying on the page for Meta Ads or treating it as a final legal notice.

1. **Legal entity name, entity type and registered address.** Deliberately omitted. Confirm the actual legal seller/data fiduciary identity (proprietorship, partnership, LLP or company), and whether an address must appear in the policy or Meta's forms.
2. **Email provider and mailbox handling.** Which provider hosts `hello@lappymedia.com`, who has access, whether mail is auto-forwarded, and whether emails are copied into any third-party tool. The policy names only "email services" generically.
3. **Where Meta Instant Form leads are received and stored.** Meta Lead Center download, email notification, spreadsheet, CRM, or another tool; who can access them. Policy says only that Meta shares the lead details with Lappy Media.
4. **WhatsApp account type and message handling.** WhatsApp Business app on a phone versus WhatsApp Business Platform/API through a provider; whether chats are backed up, exported, archived or stored in any tool; whether catalogues/quick replies/automation are used. Policy does not claim any CRM/database stores chats.
5. **Any other systems that touch enquiry data.** CRM, spreadsheets, diallers, call tracking, calendar tools, invoicing/accounting software, shared drives, marketing or SMS tools. Section 08 names only categories (service providers, professional advisers, legal requirements).
6. **Actual retention periods and deletion process.** The policy uses "as long as reasonably necessary" and "reasonable period" wording. Confirm how long enquiry records are actually kept, who deletes them, how deletion works across email, WhatsApp, phones, backups and spreadsheets, and whether any statutory retention applies.
7. **Security measures actually in place.** Section 12 makes a general commitment to "reasonable technical and organisational measures". Confirm access controls, 2FA, device security, backups and how Meta/email/WhatsApp account access is managed so this statement is accurate.
8. **Marketing and opt-in practice.** Section 07 mentions consent-based communication. Confirm whether Lappy Media sends promotional messages/emails at all, how opt-in is captured, and how opt-out is handled. If no marketing is done, the clause is permissive and harmless but can be simplified.
9. **Who handles privacy requests at `hello@lappymedia.com`.** Confirm the mailbox is monitored, who verifies identity, who approves deletion/withdrawal, and the expected response time. The policy says only "within a reasonable time and as required by applicable law".
10. **Vercel dashboard features.** The repository has no Vercel Analytics, Speed Insights, Log Drains or monitoring code, but these can be enabled from the Vercel dashboard without touching the repo. Confirm none that process visitor data beyond standard hosting logs are enabled. Also confirm the domain `lappy-media.vercel.app` is the only production host in use.
11. **Production parity.** Confirm the live deployment is built from this repository and that Vercel has not injected extra scripts/analytics (preview toolbar, analytics snippet, etc.). Re-audit the live HTML after any deployment or Vercel setting change.
12. **Final Meta Instant Form fields and notice text.** Confirm the published form matches the policy's field list (name, phone number, email if provided, company/factory name, business type, manufacturing/business stage, website requirement, project-related information) and that the form includes Meta's required privacy/notice wording. If a field is added or removed, update section 05 and its "Last updated" date.
13. **WhatsApp contact number(s) and outreach practice.** Confirm which number(s) are used, that follow-up happens only after the person submits the form (or otherwise provides the number), and whether outreach happens by call, WhatsApp or both.
14. **Sharing with professional advisers.** Section 08 mentions accountants/lawyers "where necessary". Confirm this reflects actual practice; remove if not desired.
15. **Cross-border processing.** Meta, WhatsApp and Vercel may process data outside India. The policy currently does not state storage locations. Confirm whether any additional disclosure is needed when the DPDP Act's cross-border provisions take effect (13 May 2027).
16. **Social media links.** Footer icons currently point to platform homepages (`instagram.com`, `linkedin.com`, `x.com`, `youtube.com`), not to Lappy Media profiles. This does not affect the privacy statements, but the links should be corrected or removed separately.
17. **Age of audience.** Section 16 states the Website and services are intended for businesses and people aged 18+. Confirm this is accurate and that no under-18 audience is targeted.
18. **Legal review.** Have a lawyer read the policy once the items above are confirmed. This page is a practical privacy notice, not a substitute for legal advice.

---

## 7. Assumptions to verify before using this page as the Privacy Policy URL in Meta Ads

- [ ] `https://lappy-media.vercel.app/privacy-policy` returns HTTP 200 publicly (no login, no Vercel Deployment Protection) after deployment.
- [ ] Direct navigation, browser refresh and deep-link hash URLs on that exact URL work.
- [ ] The live production HTML/CSS/JS matches this repository (re-run a network audit on the live URL: no unexpected analytics, pixel, cookie or chat scripts).
- [ ] The project form still only opens a `mailto:` draft and does not submit/store data anywhere.
- [ ] Meta Instant Forms are the lead channel in practice, and the fields used match section 05 of the policy.
- [ ] WhatsApp follow-up happens only after the person provides their number/submits the form, and no unlisted third-party tool stores those conversations.
- [ ] Vercel hosting logs and email processing are the only website-related processing that actually occurs.
- [ ] The "Last updated / Effective date" of 31 December 2026 is acceptable as the publication date, and the policy will be reviewed whenever a channel, tool or form changes.
- [ ] The DPDP status described (sections 13 and 5 of this file) is still current at the time of use.
- [ ] Items 1–9 and 12 in section 6 above have been confirmed by the owner. If any answer conflicts with the current wording, edit `privacy-policy.html` and update the "Last updated" date **before** attaching the URL to an ad.

---

## 8. Implementation and deployment notes

### Files added / changed

| File | Change |
|---|---|
| `privacy-policy.html` | New standalone Privacy Policy page reusing the site's header, mobile drawer and footer, with semantic sections 01–18, breadcrumb, sticky desktop table of contents, mobile contents accordion, callouts and contact band. |
| `styles.css` | Added a self-contained "Privacy policy page" block after the existing rules; existing rules untouched. |
| `script.js` | Added a small table-of-contents scroll-spy and mobile TOC link handler; existing interactions untouched. |
| `index.html` | Added a single "Privacy Policy" link to the footer's Company column. |
| `vercel.json` | Added `{ "cleanUrls": true }` so `/privacy-policy` serves `privacy-policy.html` on Vercel and `/privacy-policy.html` redirects to the clean URL. |
| `README.md` | Structure list updated to mention the new page and `vercel.json`. |
| `PRIVACY_POLICY_REVIEW.md` | This review file. |

### Route and SEO details

- Page title: `Privacy Policy — Lappy Media`
- Meta description: "How Lappy Media handles personal information shared through website enquiries, Meta Instant Forms and WhatsApp conversations."
- Canonical: `https://lappy-media.vercel.app/privacy-policy`
- Indexable (no `noindex`), Open Graph/Twitter titles, description, URL and image added.
- Semantic landmarks: skip link → header → `main` → article with one `h1` and eighteen numbered `h2` sections → footer. Table of contents links resolve to all eighteen section IDs; no duplicate IDs.

### Change triggers (update the policy if any of these happen)

- Adding Meta Pixel, Google Analytics/GTM, Vercel Analytics, cookies, consent banners, chat widgets, embeds or any tracking script to the Website.
- Adding a real website form backend, CRM, email-marketing/newsletter tool, WhatsApp Business API/BSP, dialler or automation that stores enquiry data.
- Changing the email provider in a way that introduces a third-party enquiry workflow, or changing hosting provider.
- Changing Meta Instant Form fields or adding other ad platforms' lead forms.
- Any change in the DPDP commencement timeline or applicable law.

---

*Prepared as part of the Privacy Policy implementation on 31 December 2026. Nothing in this file or the published Privacy Policy is legal advice.*