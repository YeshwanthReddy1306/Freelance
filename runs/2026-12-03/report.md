# Outreach run 2026-12-03 (Thursday)

## Action needed

- **No positive replies, so no builds are owed.** No 48-hour clocks are running.
- **No bounces** since the last run.
- **Three human replies to the 30 Nov / 2 Dec notes. You had already answered all three by hand, so nothing is waiting on you:**
  - **Harold Kaplan Pottery:** he replied "You are incorrect, the class is upcoming." He was right: 7 Jan 2027 is a Thursday, so the 30 Nov pitch was wrong. You apologised the same day. I marked it `negative` and added it to `do_not_contact.csv`.
  - **Bridger Forge (Colton):** the Wind River Bowie was sold elsewhere, which is why the price was cleared. The newsletter "storage" note was only in the page code, so shoppers never saw it. Colton confirmed sign-ups work. You sent a screenshot and a "sorry for the false alarm". Marked `closed`; don't pitch again.
  - **Scriptorium Pen Company (Renée Meeks):** she has been unwell for months and works slowly. You sent a kind close on 3 Dec. Added to `do_not_contact.csv`.
  - **Lesson from these replies:** two of the three replies corrected us. Today's drafts only flag things a shopper can see in a normal browser, and I checked each claim against the live page. I left out date logic and anything that only shows in the page code.
- **More outreach went out outside the pipeline.** About 25 emails were sent between 30 Nov and 3 Dec: about 10 on 1 Dec and about 16 on 2 Dec. That breaks the 5-a-day cap (rule 4). I logged 19 new brands from Sent mail in the ledger. Issues to look at:
  - **Generic inbox:** `info@mauicoffee.com` (rule 2).
  - **Two people at one brand on the same day:** Kaki's / FNA Group, Singapore (pamela@ and christinalim@). The brand is also outside the US.
  - **Birdbuddy:** another email went to both franci@ and kyle@ (two recipients, and an offer-first subject), even though the rules say to use their partner form.
  - **Ad-angle first touches,** such as "your black friday ads" to Roofnest, Kammok, Vyper and others. They don't follow the problem-first rule. Several went to named addresses whose source was never recorded (rule 3 risk).
  - **Most of today's research time went on outreach state, so please pause the extra sends.** The daily cap is there to protect your Gmail sender reputation.
- **WOLFBOX** still has no reply and was told a demo exists; it still needs deploying.

## Today's drafts (4, saved in Gmail and **not sent**)

Every draft is problem-first, with no offer. Each has one recipient and no CC, and all 4 pass `check_drafts.py`. Each address appears on the brand's own site, and I checked Gmail for earlier contact with each brand (none found).

| Brand | Address | Source | Offer | Tool idea | Ad angle | Instagram | LinkedIn | Gmail draft |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Small Batch Jam Co (Pablo Lugones, founder) | pablo@smallbatchjamco.com | [about page footer](https://smallbatchjamco.com/pages/about-us) | A | Build-your-own 3/6-jar gift box from in-stock flavours | Raven-label jam that started with a 50 lb box of blackberries | [ig](https://instagram.com/smallbatchjamco) | - | r-4584097994372641725 |
| Seawicks Candle Co. (Cara, co-owner with Michael) | cara@seawicks.com | [homepage](https://www.seawicks.com/) | A | Scent-memory quiz that builds a 3-tin Maine sampler | Boothbay Harbor shop, "memories in a jar" | [ig](https://www.instagram.com/seawicksmaine) | - | r5121744959058140906 |
| Crude Bitters and Sodas (Lindsay Lasserre, co-owner) | lindsay@crudebitters.com | [shop page menu "Contact" + footer](https://www.crudebitters.com/shop) | C | Matcher from cocktail to bitters, adding bottles + sample set to cart | Two-person Raleigh team, NC's first bitters company | [ig](http://instagram.com/crudebitters) | - | r-7597557424144247386 |
| Baxley's Chocolates (Lauren Baxley, co-owner) | baxleyschocolates@gmail.com | [contact page](https://baxleyschocolates.com/pages/contact) | A | Custom truffle box builder with milk or dark per piece | Three-generation family shop; Sugar Plums in "The Unofficial Elf Cookbook" | - | - | r3600131194847770369 |

Open them in Gmail > Drafts.

**Checker warning, explained:** for Baxley's, gmail.com doesn't match the brand domain. The site prints baxleyschocolates@gmail.com in the header of every page and on /pages/contact as the shop's own address. The About page names Lauren as co-owner, so the draft is addressed to her.

**Crude Bitters address:** the address is the target of the site's own "Contact" menu item and of the footer link labelled `lindsay@crudebitters.com`. The About page names Lindsay as co-owner of the two-person team.

### Problems seen (checked live on 3 Dec, about 05:00 ET)

- **Small Batch Jam Co:** the "Sample Packs" menu item opens /collections/sample-packs, which shows "No products found in this collection". The Black Faux-Leather Gift Box is sold out. The shop has about 135 products in total.
- **Seawicks:** shopseawicks.com has about 40 candle scents, most in a 9 oz jar and a 6 oz travel tin. I found no sampler, set or gift-bundle product among the 153 listings. The draft is hedged ("I may well be missing a page").
- **Crude Bitters:** the shop's category filter lists Shrubs, Invoice and Tshirt. All three show no products, yet the About page describes their "shrub syrup concentrates".
- **Baxley's:** the homepage says "All are available enrobed in milk or dark chocolate". The Sugar Plums page says "(Available in dark chocolate only)", and Cherry Cordials comes in dark only. This is the weakest of the four problems, and the draft says so ("a small thing").

### Full drafts

**Small Batch Jam Co** to `pablo@smallbatchjamco.com`. Subject: The Sample Packs page on your shop
> Hi Pablo, I was browsing your jams and clicked Sample Packs in the menu, but that page shows "No products found in this collection" for me, which seems like a shame in gifting season with so many flavors to choose from. The faux-leather gift box also shows as sold out, so I may be missing another way to put a set together. Who looks after the website for you? Happy to send a quick screenshot of what I'm seeing.

**Seawicks** to `cara@seawicks.com`. Subject: Choosing a few Seawicks scents as a gift
> Hi Cara, I was looking through the Seawicks shop and noticed there are dozens of scents across the jar and travel tin sizes, but I couldn't find a sampler or a way to pick a few tins as a set, which I'd guess people ask about around the holidays. I may well be missing a page that covers this. Who looks after the website for you? I can send a quick screenshot if useful.

**Crude Bitters** to `lindsay@crudebitters.com`. Subject: The Shrubs filter on the Crude shop page
> Hi Lindsay, I was on your shop page and noticed the Shrubs category in the filter comes up empty for me, even though the about page describes your shrub syrup concentrates. The same filter also lists Invoice and Tshirt categories that show nothing, though I may be missing where those items live now. Who looks after the website for you two? Happy to send over a quick screenshot.

**Baxley's Chocolates** to `baxleyschocolates@gmail.com`. Subject: Milk or dark on the Baxley's homepage
> Hi Lauren, I was reading your homepage and noticed the line saying everything is available in milk or dark chocolate, while the Sugar Plums and Cherry Cordials pages say dark only, so a milk chocolate fan shopping for gifts might get mixed up. It's a small thing, and I may be reading the homepage line too literally. Who looks after the website for your family? Happy to send a quick screenshot of both spots.

## Skipped

- **Generic inboxes only:** Finding Home Farms (hello@), Blake Hill Preserves (info@, also larger), Dahlia Press, The Wooden Wagon, Curio Spice, Little Seed Farm (Freshdesk), Wildwood Candle Co, Ardent Flame Candles, Brown's English Toffee, High Lawn Farm, American Bench Craft.
- **No email found:** Balsam Woods Farm, Tierra Verde Farms, Lionheart Prints.
- **No named owner on the site:** Mountain Stone Candle, My Unique Wooden Toys.
- **Already in the ledger:** Traveller Trading Co (same address as Trav Trading Co).
- Fewer than 5 brands passed after two research batches, so I stopped at 4 rather than pad the list.

## Send plan

- Send at most 5 a day, by hand, 4-5 minutes apart (rule 4). Today's 4 drafts fit, as long as nothing else goes out today. **About 1 email has already gone out today** (Holme & Hadfield, 09:19 UTC), so send at most 4 more.
- Send Small Batch Jam Co first: it has the strongest problem, and that problem matters most in the gifting season.
- Older backups still to use: BackYardHive and Blum Tool Co. (form messages in `runs/2026-11-30/form_messages.md`), and Beekind and Savor Blends (re-verify first).
