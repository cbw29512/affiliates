# Affiliate Page System Blueprint

## Project Name
Affiliates

## First Campaign
Kikoff referral page

## Local Project Path
`C:\Users\divcl\OneDrive\Desktop\Affiliates`

## Objective
Build a repeatable, honest affiliate/referral landing page system that can rank in Google by publishing useful first-person review pages with clear disclosures, factual claims, structured data, and reusable templates.

The first page will explain the user's real experience with Kikoff and link to the user's Kikoff referral URL:

`https://kikoff.com/refer/FQY767IS`

## Non-Negotiable Rules

1. Do not invent personal results.
2. Do not claim guaranteed credit score improvement.
3. Do not imply Kikoff is free if the specific product or plan has monthly costs.
4. Clearly disclose referral/affiliate compensation near the top of the page and near referral links.
5. Mark outbound referral links as sponsored/nofollow.
6. Use plain-language pros, cons, who it is for, who should avoid it, and FAQ sections.
7. Every future affiliate page must follow the same data schema and proof checklist.
8. Claims must be sourced from the company website, official help center, user-provided proof, or clearly labeled as personal experience.

## Definition of Done

The MVP is done when:

- [ ] Repository has a working static site or lightweight app.
- [ ] Homepage lists available affiliate reviews.
- [ ] First Kikoff review page exists.
- [ ] Kikoff page includes disclosure above the first referral link.
- [ ] Kikoff page includes honest personal-experience sections.
- [ ] Kikoff page avoids unsupported income, credit-score, or approval guarantees.
- [ ] Referral links use `rel="sponsored nofollow noopener noreferrer"`.
- [ ] Page has SEO title, meta description, canonical URL placeholder, and OpenGraph tags.
- [ ] Page has FAQ schema or a structured FAQ block ready for schema.
- [ ] Page has a reusable data object so future affiliate apps can be added without rewriting the whole site.
- [ ] All copy has a claim-audit checklist.
- [ ] The build/test command passes locally.
- [ ] Deployment target is documented before public launch.

## Data Schema

Each affiliate page should be represented by a structured record before page rendering.

```json
{
  "id": "kikoff",
  "status": "draft",
  "brandName": "Kikoff",
  "category": "Credit building app",
  "pageSlug": "kikoff-review",
  "referralUrl": "https://kikoff.com/refer/FQY767IS",
  "disclosureText": "This page contains a referral link. If you sign up through it, I may receive a referral credit or benefit. I only recommend products based on my actual experience or clearly sourced research.",
  "userExperience": {
    "usedByUser": true,
    "proofStatus": "needs_user_proof",
    "summary": "Personal experience copy must be written from real user results only. Do not invent numbers."
  },
  "officialClaims": [
    {
      "claim": "Kikoff offers credit-building products with no credit check, no hidden fees, and no interest, subject to product terms.",
      "sourceType": "official_site",
      "sourceUrl": "https://kikoff.com/",
      "status": "needs_periodic_recheck"
    },
    {
      "claim": "Kikoff's help center says eligible active users may receive a referral link from their dashboard, and referral credits depend on the assigned user group and qualifying signup/payment behavior.",
      "sourceType": "official_help_center",
      "sourceUrl": "https://kikoffsupport.zendesk.com/hc/en-us/articles/22696891564301-Does-Kikoff-offer-a-referral-program",
      "status": "needs_periodic_recheck"
    }
  ],
  "seo": {
    "title": "My Honest Kikoff Review: What Helped Me and What to Know First",
    "description": "A plain-English Kikoff review based on real experience, including what it does, who it may help, referral disclosure, pros, cons, and things to check before signing up.",
    "canonicalUrl": "https://affiliates.example.com/kikoff-review"
  },
  "riskNotes": [
    "Credit results vary by person.",
    "Late or missed payments can hurt credit.",
    "Terms and pricing can change, so users should verify details directly with Kikoff before signing up."
  ]
}
```

## State Logic

Affiliate pages move through these states:

1. `idea` — brand/referral idea identified.
2. `researching` — official claims and program terms being verified.
3. `draft` — page copy exists but is not approved.
4. `claim_audit` — every claim is checked against proof/source.
5. `ready_for_build` — page can be rendered into the site.
6. `published` — page is live.
7. `needs_recheck` — pricing, terms, or referral details may have changed.
8. `retired` — page removed or no longer promoted.

No page should move to `published` unless disclosure, referral-link attributes, SEO metadata, and claim audit all pass.

## First Page Copy Sections

The Kikoff page should include:

1. Hero: honest review positioning.
2. Disclosure: referral link notice.
3. Short answer: who Kikoff may be useful for.
4. My experience: user-provided facts only.
5. What Kikoff does in plain English.
6. Pros.
7. Cons / watch-outs.
8. Who should consider it.
9. Who should skip it.
10. Referral CTA.
11. FAQ.
12. Final plain-English recommendation.

## Repeatable Template Fields

Future affiliate pages should only need:

- Brand name
- Category
- Referral or affiliate URL
- Official sources
- User experience/proof
- Pros
- Cons
- Target audience
- Avoid-if list
- FAQ
- SEO metadata

## Claim Audit Checklist

Before publishing any page:

- [ ] Is every product/pricing claim sourced?
- [ ] Are personal results real and user-provided?
- [ ] Are variable outcomes labeled as variable?
- [ ] Are referral/affiliate disclosures visible?
- [ ] Are outbound affiliate/referral links marked sponsored/nofollow?
- [ ] Are medical, financial, legal, or credit claims conservative and non-guaranteed?
- [ ] Is the page helpful without requiring the user to click the referral link?

## Initial Build Recommendation

Use a simple static site first. Avoid backend complexity until the first affiliate page is published and indexed.

Recommended MVP stack:

- Vite
- React
- TypeScript
- Static JSON/TS data records
- GitHub Pages, Cloudflare Pages, or Vercel for deployment

## Next Implementation Step

Create the site skeleton, affiliate data file, and first Kikoff draft page. Keep files modular; split any file over 150 lines.
