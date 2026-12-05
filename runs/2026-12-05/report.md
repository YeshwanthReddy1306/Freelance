# Outreach run 2026-12-05 (Saturday)

## Action needed

- **No positive replies, so no builds are owed.** No 48-hour clocks are running.
- **No bounces and no brand replies** since the 4 Dec run. The inbox only had newsletters. There was also a promo from Redwood Outdoors, which is on the do-not-contact list; no action needed.
- **5 emails went out by hand on 4 Dec** (about 16:37 UTC). They are now logged in the ledger:
  - **Gates Hollow** (yesterday's draft)
  - **Baxley's Chocolates** (baxleyschocolates@gmail.com)
  - **Crude Bitters** (lindsay@)
  - **Seawicks** (cara@)
  - **Small Batch Jam Co** (pablo@)

  The last four never went through this pipeline. With today's 5 drafts, check the daily cap before sending.
- **Yesterday's Three Trees and Copperpeace drafts haven't been sent yet.** They are still in Gmail Drafts.
- **WOLFBOX** still needs its demo deployed. It was told on 16 Nov that one exists.

## Today's drafts (5, saved in Gmail and **not sent**)

Every draft is problem-first, with no offer.
- Each address appears in the visible text of the brand's own site. I checked this in a real browser (Playwright `innerText`).
- Gmail shows no earlier contact with any of these domains, and none is in the ledger.
- I re-opened every problem page myself on 5 Dec.
- All 5 pass `check_drafts.py` with no warnings.

| Brand (owner) | Address | Source | Offer | Tool idea | Ad angle | Instagram | LinkedIn | Gmail draft |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bonsai Tonight Store (Jonas Dupuich) | jonas@bonsaitonight.com | [about](https://store.bonsaitonight.com/pages/about) | A | Starter-kit builder that compares the 6 kits with buying tools one by one | A bonsai teacher's own tool picks: "no need to upgrade" | [ig](https://www.instagram.com/bonsaitonight/) | - | r4000964213815434485 |
| Spicekick (Michelle Dudash, founder) | michelle@spicekick.com | [contact](https://spicekick.com/pages/contact-us) | A | Build-your-gift-box bundler with a side-by-side view of the 9 sets | Dietitian-made 20-minute dinners | [ig](https://www.instagram.com/spicekick.foods/) | - | r-6092921062270783951 |
| Oak City Spice Blends (Michel McNeese, founder) | michel@oakcityspiceblends.com | [Raleigh Rub page](https://www.oakcityspiceblends.com/product-page/no-9-raleigh-sauce) | A | Flavour finder plus a 3/5/7-blend gift set bundler | 14th-century recipes for tonight's dinner | [ig](https://www.instagram.com/oakcityspiceblends/) | - | r1995233308713063895 |
| Sofia Invitations and Prints (Sofia M. Liotta, founder) | sofia@sofiainvitations.com | [about](https://www.sofiainvitations.com/aboutus) | A | Invitation suite builder (style, ink, belly band, guest count) that feeds "Get A Quote" | Antique letterpress and laser-cut process ASMR | [ig](https://www.instagram.com/sofiainvitations/) | - | r911778783500970648 |
| Lucky Dog Hot Sauce (Scott Zalkind, founder) | scott@luckydoghotsauce.com | [about](https://luckydoghotsauce.com/pages/about-us) | A | Heat-ladder 4-pack builder that names the 4 sauces in each box | "Hot sauce that doesn't ruin your food"; gift for the hard-to-buy-for | [ig](https://www.instagram.com/luckydoghotsauce) | - | r-8588551787028509709 |

Open them in Gmail > Drafts.

**Address notes:**
- **Lucky Dog:** scott@ appears in the line "For wholesale pricing and terms, please contact Scott Zalkind at…". It is also shown under his signature as founder.
- **Spicekick:** michelle@ is given for online-order questions and is shown in every footer.

Both are the founders' own named addresses, not generic inboxes.

### Problems seen (re-checked 5 Dec, visible in a normal browser)

- **Bonsai Tonight:**
  - The 6 tool kits, each labelled "Bundle and save" (Basic, Basic Small, Deluxe, Repotting, Stainless, Carving), are not among the 113 items in [Bonsai Tools](https://store.bonsaitonight.com/collections/bonsai-tools).
  - They are also missing from all 30 category tiles on the homepage. They show up in [search](https://store.bonsaitonight.com/search?q=kit) and under "You may also like".
  - The About page says: "Selecting the right tools can be difficult, especially if you're new to bonsai."
- **Spicekick:** The [Holiday Spice Gift Set (4-Pack Spice Kits)](https://spicekick.com/products/holiday-food-gift-box-4-pack-spice-kits-gluten-free-dairy-free-vegan-friendly) says it "features a spice gift set with seven of our top-selling spice kits". Under "Flavors include:" it lists only Chili, Taco, Lettuce Wrap and Sloppy Joe. The [gift boxes page](https://spicekick.com/collections/food-gift-boxes) has two 7-packs with the same seven flavours.
- **Oak City:** The [Raleigh Rub page](https://www.oakcityspiceblends.com/product-page/no-9-raleigh-sauce) shows two ingredient lists:
  - "Ingredients: Black Pepper, Chili Powder, Garlic Powder, Onion Powder, Paprika, Salt, Sugar"
  - "INGREDIENTS: Black Pepper, Chili Powder, Garlic, Onion, Hot Paprika, Salt, Sugar"
- **Sofia Invitations:** The [Color Options page](https://www.sofiainvitations.com/purchase/p/colors) ($10.00) reads "SOLD OUT … Purchase Swatch Sample Pack below!", and only "Sold Out" follows.
- **Lucky Dog:** On the [4-Pack Gift Box page](https://luckydoghotsauce.com/products/4-pack-smoked-hot-pepper-sauces), shoppers see "Liquid error (layout/theme line 245): Could not find asset snippets/quantity-breaks-now.liquid". The banner says "4-Pack Gift Boxes from $41.95!", but the page price is $41.99.

### Full drafts

Every draft is addressed "Hi <first name>," and signed with the standard signature.

**Bonsai Tonight** to `jonas@bonsaitonight.com`. Subject: The tool kits in your Bonsai Tonight store
> I was browsing the Bonsai Tools section of your store and noticed the tool kits, like the Basic Tool Kit and the Deluxe kit, don't seem to appear there or in any of the category tiles on the front page; I only found them by searching for the word kit. Your About page says choosing tools is hardest for people new to bonsai, and a kit is probably where they'd start, though I may be missing a link somewhere. Who looks after the store for you? Happy to send a quick screenshot of what I'm seeing.

**Spicekick** to `michelle@spicekick.com`. Subject: Seven or four kits in the Holiday Spice Gift Set
> I was looking at the Holiday Spice Gift Set on your site and noticed the description says it holds seven of your top-selling spice kits, while the flavor list underneath shows four, which matches the 4-pack in the title. Someone comparing it with your 7-pack sets on the gift boxes page might not be sure which one to choose, though I may be missing something. Who looks after the website for you? Happy to send a quick screenshot of the page.

**Oak City Spice Blends** to `michel@oakcityspiceblends.com`. Subject: Two ingredient lists on the Raleigh Rub page
> I was reading the Raleigh Rub page and noticed it shows two ingredient lists, the first with paprika and garlic powder and a second one further down with hot paprika, so a customer who is careful about heat might not know which one is right. It may just be an older version of the text left on the page, and I could be reading it wrong. Who looks after the website for you? I can send a quick screenshot of both spots if that helps.

**Sofia Invitations** to `sofia@sofiainvitations.com`. Subject: The swatch sample pack on your Color Options page
> I was looking at the Color Options page in your shop and noticed it says to purchase the swatch sample pack below, but the only button I could find there says sold out, so a couple choosing ink and foil colors may not see how to get samples. I may be missing another page where the swatches are sold. Who looks after the website for you these days? Happy to send a quick screenshot of what I'm seeing.

**Lucky Dog Hot Sauce** to `scott@luckydoghotsauce.com`. Subject: An error line on your 4-Pack Gift Box page
> I was looking at the 4-Pack Gift Box page and noticed a line of error text near the bottom that reads Liquid error, could not find asset, which looks like a leftover from an app or theme change. The banner across the top also says the boxes start a few cents lower than the price on the product page, though I may have caught it mid-update. Who looks after the website for you? Happy to send a quick screenshot of both.

## Skipped

- **Verified reserve:**
  - **Culture Hot Sauce:** "Chef Dave" Krueger. dave@culturehotsauce.com is shown on the [wholesale page](https://www.culturehotsauce.com/pages/wholesale). The Best Seller's Pack sale bundle isn't in the Gift Sets collection. You can use it on a lighter day.
- **Weak fit:**
  - **woodentoy.com:** solo maker who takes orders by email or phone, with no cart.
- **Form or owner route only:**
  - **Thunderworks Games:** owner Keith Matejka asks for info@ or the contact form.
  - **Spice Pilgrim and Hodgins Harvest:** contact form only.
- **No owner named:**
  - **Guided By Mushrooms:** worker-owned; michael@ is the sales address.
  - **Banta Modelworks:** an address is shown, but the owner is never named.
- **Generic or brand-only inbox:** Creative Crafthouse, American Bench Craft, Dahlia Press, Little Flower Soap, Falls River Soap, Huckle Bee Farms, Finding Home Farms, Paper & Ink Arts, K. A. Artist, Rosehill Sourdough, Tiger Mushroom Farms, Buffalo Billfold, Bonsai Outlet, Lost Dutchman Leather, Curio Spice, Green Village Soap, Queen Majesty, Hellfire.
- **No visible email:** Lost Buddy Spices, Old Town Spice Shop, Lionheart Prints, Calibonsai, Tycoon Games, and about 40 smaller hobby and aquarium sites the helper agents checked.
- **Outside the US:** FrostyFly (Canada).

## Send plan

- Send at most 5 a day by hand, 4-5 minutes apart (rule 4).
- 5 went out on 4 Dec, and 2 drafts from that day (Three Trees, Copperpeace) are still unsent. Send today's 5 across today and Monday rather than all at once, or send the two older drafts first.

## Note on git

- The runbook says to push to `main`, but this cloud session may only push to its own branch. I committed to `claude/epic-archimedes-31exna`, as the 4 Dec run did.
- `main` is several runs behind that branch. Merge it when convenient.
