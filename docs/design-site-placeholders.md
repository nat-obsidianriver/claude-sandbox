# What Nat still needs to fill in

Sample-pack landing page, branch `claude/zealous-allen-ppiphr`, 2026-12-06. Everything here is
optional for a preview, but item 1 blocks the deploy: the QA gate fails while any `$__` is left.

## 1. Starting prices (blocks deploy)

File: `src/content/services.yaml`. Replace each `From $__` with a number, e.g. `priceText: From $4 each`.

| id | Shows as | Your notes have |
|---|---|---|
| `coasters` | Coasters, From $__ each | nothing for coasters |
| `leather-patches` | Leather patches, From $__ each | nothing |
| `signs-and-menu-boards` | Signs, menu boards and plaques, From $__ each | nothing |
| `metal-tags` | Metal tags, From $__ each | nothing |
| `carved-signs` | Carved signs, From $__ | nothing published (the old drafts had "$75 minimum + $50/hr" design time) |
| `guest-book-monograms` | Wedding guest-book monograms, From $__ | brain: 18" $95, 24" $135, 27" $189; the local showpiece $300 |
| `closing-gifts` | Realtor closing gifts, From $__ each | Walnut catalog: $26 B2B in lots of 10–25 |

Then: `npm run build && npm run gate` must say GATE PASSED.

## 2. Photos (page works without them)

Real work only. Save as `src/assets/work/<id>.jpg` and add one line per photo in `src/data/photos.ts`
(instructions at the top of that file). Or drop them in a Drive folder and ask Claude to wire them in.

| Card | id | What to shoot |
|---|---|---|
| Samples: coaster | `coasters` | A logo coaster, ideally on a bar top |
| Samples: leather patch | `leather-patches` | A patch, on a hat if possible |
| Samples: basswood | `signs-and-menu-boards` | A basswood sign or menu board |
| Samples: metal tag | `metal-tags` | An anodized tag with the QR |
| What we make: bars | `bars` | Coasters + menu board together (the bar customer's order, with their OK) |
| What we make: realtors | `realtors` | A closing-gift keepsake |
| What we make: signs | `signs` | A large carved sign |
| What we make: weddings | `weddings` | **Now uses the foot-of-the-S crop.** You said the whole S can be shown: the full photo is only on your machine (`H:\minions\monogram-photo\`), and the brain says those files show the couple's names and date. Supply a version you're happy to publish |

## 3. Links

`site.config.ts` → `business.sameAs`. Each URL becomes a footer link and a JSON-LD `sameAs`.

- [ ] Facebook page URL (the brain only has a Marketplace share link, not a page)
- [ ] Instagram URL, if any
- [ ] Google Business Profile URL, once it exists. Set it up as a service-area business
      (Tuscaloosa, Northport, Birmingham) with the address hidden, since the address is your home

## 4. Deploy order (Lambda first)

The new form sends fields the live Lambda doesn't know, and it allows phone-only requests, which
the live Lambda rejects. **Deploy the Lambda before the site**:

1. `python3 -m unittest inquiry/test_app.py` (7 tests)
2. `MSYS_NO_PATHCONV=1 bash deploy/provision-inquiry.sh` (updates `design-obsidianriver-inquiry` in place)
3. `npm run build && npm run gate` (needs item 1 done)
4. Commit, push, then `node scripts/deploy.mjs --bucket design-obsidianriver-site --distribution EDYDNY9NGJXTK --url https://design.obsidianriver.com --profile ObsidianRiver`
5. `node scripts/test-offer-code.mjs --url https://design.obsidianriver.com --live` sends one marked
   test request; look for "Quote [TEST-QR] Coasters from Automated test, please ignore" in your inbox

## 5. Outside this repo

- [ ] **`obsidianriver.com/lasers` returns 404.** The 2025 sample insert letter printed it. Add a 301
      on the apex site to `https://design.obsidianriver.com/?src=lasers`.
- [ ] QR codes on new tags: `https://design.obsidianriver.com/?src=<offer code>`, with the same value
      as the tracker's "Offer code" column (e.g. `?src=BAR10`, or a per-business slug). `?code=` also works.
- [ ] ObsidianClaw `projects/design-obsidianriver.md` still describes the wedding-only page; update it after deploy.

## 6. Copy to confirm (written from your brief; check nothing overclaims)

- Coasters "wood and slate"; patches "for hats, aprons and bags"; tags "anodized aluminum… logo, a QR code or both"
- "Our CNC router carves signs up to 4 by 4 feet" (48 x 48 in travel)
- Realtor gifts "made in batches"; "Venues and planners can order for their couples"
- Pickup in Tuscaloosa; service area Tuscaloosa, Northport, Birmingham
