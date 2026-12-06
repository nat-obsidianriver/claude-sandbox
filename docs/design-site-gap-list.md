# design.obsidianriver.com: gap list against the sample-pack landing-page brief

Prepared 2026-12-06. Nothing has been changed, pushed or deployed.

## Where things live (confirmed)

| Thing | Where |
|---|---|
| Live site | https://design.obsidianriver.com/: Astro 5 (site-core 1.2.1) on S3 `design-obsidianriver-site` + CloudFront `EDYDNY9NGJXTK` |
| Source | GitHub `nat-obsidianriver/design-obsidianriver-site` (private), one commit, 2026-11-06. **Not** `claude-sandbox`, which is an unrelated placeholder |
| Form backend | Lambda `design-obsidianriver-inquiry` (`inquiry/app.py`) behind HTTP API `zv3jyg9trj`; SES mail to nat@obsidianriver.com, Reply-To the visitor, nothing stored. Tested end to end 2026-11-06 |
| Deploy | `node scripts/deploy.mjs --bucket design-obsidianriver-site --distribution EDYDNY9NGJXTK --url https://design.obsidianriver.com --profile ObsidianRiver` (needs your AWS profile; this session has none) |
| Brain | GitHub `ObsidianClaw`: `projects/design-obsidianriver.md`, `projects/obsidian-river-designs.md`, `projects/wedding-monogram-line.md`, `docs/plans/laser-mailers-2026-11.md`. Site facts contract: `CONTENT-PACK.md` in the site repo |
| Tracker | Drive: "Obsidian River Designs – Sample Pack Tracker" (Offer code column, 5 segments, $6/pack) |

## What the live page is today

A one-page showcase built for **wedding guests** who saw the maple S at the 2026-11-07 wedding: hero "Your name in maple and walnut.", the S detail crops, the real G-code toolpath with a job sheet, a short "slate and walnut gifts" line, and a quote form. Its fast, accessible, mobile-first engineering (QA gate: Lighthouse LCP ≤ 1.8 s on Slow 4G, axe, html-validate, JSON-LD, llms.txt and WebMCP) is solid and worth keeping.

## Gaps against the brief

| # | Requirement | Live site today | Gap | Size |
|---|---|---|---|---|
| 1 | Headline: what you make, for whom (local businesses + gifts + weddings) | "Your name in maple and walnut." Speaks to a wedding guest only | **Missing.** A bar owner holding a coaster sees nothing for them | Copy |
| 2 | "Got our samples?" section, sample → product → "from $X" | None | **Missing entirely.** And CONTENT-PACK §4 (your rule, 2026-11-06) says *no prices anywhere*. **Conflicts with the brief; your call** | New section + decision |
| 3 | Product categories with real photos: bar/restaurant, realtor gifts, weddings, CNC signs | Monogram (4 name-free crops of the S) + one line on slate/walnut gifts | **Missing** bar/restaurant, realtor and CNC-sign categories. CONTENT-PACK's do-not-claim list *bans* "signs, plaques, relief carving" until you confirm them with photos. **No photos of coasters, patches, basswood, metal tags or signs exist in the repo or the brain** | Photos needed |
| 4 | Quote form: name, business, email **or** phone, interest, quantity, timeline, offer code prefilled from `?src=`/`?code=` | name*, email*, phone, kind (Monogram / Slate or walnut gift / Something else), wording, size, date, details* | **Missing:** business, quantity, offer code, src capture, and the business-oriented interest options. Email is required (the brief allows email *or* phone). Details is required (heavy on a phone). The Lambda drops unknown fields, so **backend change too** | Form + Lambda |
| 5 | Links to Etsy + social; how it works (logo → proof → make → ship/pickup) | Etsy in the footer only; FAQ says "reply by email with a price", "we add shipping" | **Missing:** social links, a 4-step how-it-works, proof step. Pickup is on the do-not-claim list (it was later reversed for the monogram line 2026-11-08) | Copy + decision |
| 6 | Fast, mobile-first | Yes: gated LCP/CLS budgets, sticky "Start your piece" bar | **OK.** Keep the gate; new images must stay inside the 700 KB page budget | — |
| 7 | Local SEO: title/description, name, service area, GBP link | Title + description present, LocalBusiness JSON-LD, areaServed = Tuscaloosa, AL | **Partial.** Description is wedding/monogram only; service area is Tuscaloosa only (confirm); no Google Business Profile (none exists yet); `sameAs` is empty (add Etsy) | Copy + decision |
| 8 | (found) `?src=` attribution | No analytics, no param handling | `?src=` is never read or carried into the inquiry, so a pack→quote can't be matched to the tracker | Form |
| 9 | (found) **Old sample-pack link is dead** | — | The 2025 "Insert For Laser Samples" letter points to **obsidianriver.com/lasers → 404**. Any pack still out there leads nowhere. Fix: a CloudFront redirect on the apex to `https://design.obsidianriver.com/?src=lasers` | Infra (apex distribution) |
| 10 | (found) agents.md / llms.txt / agent-data.json say "no prices, no offers" | — | Must be regenerated to match whatever the page says (they build from the same facts, so this follows automatically if the content is changed in the right files) | Automatic |

## The one real conflict

The brief asks for "from $X" prices, CNC signs, leather patches, metal tags and pickup. The site's facts contract, written from your answers on 2026-11-06, forbids exactly those until you confirm them. The brief is newer and probably reflects your current intent, but I won't override a written rule of yours without a yes.

## Status after the build (2026-12-06)

Built on branch `claude/zealous-allen-ppiphr` of `design-obsidianriver-site`, commit `538ee8f`, **local only: not pushed, not deployed.**

| # | Gap | Now |
|---|---|---|
| 1 | Headline | "Your logo, engraved and carved." + lede naming coasters, patches, menu boards, tags, carved signs, Tuscaloosa to Birmingham, weddings and gifts |
| 2 | Samples section | "Got our samples? Here's what we can make for you." 4 cards (coaster, leather patch, basswood, metal tag) → product → `From $__` → "Quote …" link that preselects the form. Shows "Your offer code X is already in the quote form" when the URL carries one |
| 3 | Categories | Bars and restaurants, Realtor closing gifts, Weddings (with the real S photo), Carved signs (links to the G-code toolpath as CNC proof). Photo slots wait for your photos |
| 4 | Quote form | name*, business, email **or** phone, interest*, quantity, timeline, offer code (prefilled from `?code=`/`?src=`), notes. Lambda updated to match; offer code leads the email subject |
| 5 | Etsy/social, how it works | Footer links come from `sameAs` (Etsy now; add FB/IG/GBP). Four steps: send logo → approve proof → we make it → ship or pick up |
| 6 | Fast, mobile | Gate: LCP ~1730 ms (budget 1800), 0 axe violations, HTML 11.8 KB gz (smaller than before) |
| 7 | Local SEO | Title "Laser engraving + CNC signs, Tuscaloosa"; new description; areaServed Tuscaloosa, Northport, Birmingham; Etsy in `sameAs`; GBP slot ready |
| 8 | `?src=` attribution | Captured in a hidden field and in the email |
| 9 | `/lasers` 404 | Not fixed: it's on the apex site. Listed in placeholders |

Tests: Lambda 7/7, offer-code e2e 14/14, QA gate 15 pass / 1 warn (no geo, as before) / 1 **intended** fail (unfilled prices).
What you still need to supply: `docs/design-site-placeholders.md`.
