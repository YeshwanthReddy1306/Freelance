# Outreach run 2026-12-23 (Wednesday)

## Action needed

- **No positive replies on any pipeline brand, so no builds are owed.** There were no bounces from pipeline brands. One unrelated bounce came in: wu@tlg.sg, sent outside the pipeline.
- **Outside the pipeline:** Harish at Swift Cargo copied in Resham, and you already replied to Resham at 09:06 UTC. Watch for Resham's answer.
- **The 22 Dec drafts (Bee's Nees, Sterling Tool Works, The Leather Smithy, Brookwood Leather)** have had no replies so far.
- **About 40 non-pipeline drafts from 22 Dec are still in Gmail** (aametals, libman, scimplify and others). I did not touch them.
- **This run is committed to the session branch `claude/epic-archimedes-x8hauk`, not `main`.** This environment only allows pushes to that branch. `main` is still behind: it is missing the 22 Dec and 23 Dec runs.

## Today's drafts (5, saved in Gmail, NOT sent)

I searched Gmail (all mail including sent, plus drafts) and the ledger for each domain and address. None had any earlier message or draft.

Every address appears verbatim on the brand's own site. For Oceana Ukuleles and The Nibsmith, the address is protected by Cloudflare: it shows in a browser, and I decoded the protection to confirm the address. All 5 drafts pass `check_drafts.py`, and their bodies are 57 to 60 words. The checker raises one warning on each ("no 'who looks after the website?'"). That is intended: Heisenberg's rule D replaces that question with a yes/no question.

| Brand (owner) | Address | Source | Offer | Tool idea | Ad angle | Instagram | Gmail draft |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mushroom Adventures (Donald Simoni) | Donald@mushroomadventures.com | [homepage](https://www.mushroomadventures.com/) | A | "Which kit fits my kitchen?" picker plus a combo bundle | Mushrooms on your counter in 2-3 weeks; family farm since 1996 | - | [open](https://mail.google.com/mail/?authuser=smileyesh2007@gmail.com#all?compose=thread-f:1885362197904418177%2Bmsg-a:r-3200240907864363570) |
| Oceana Ukuleles (Zac Steimle) | zac@oceanaukuleles.com | [contact](https://www.oceanaukuleles.com/contact) | A | Ukulele matchmaker (size, tonewood, budget) | Luthier at the bench; koa vs maple sound hooks | [ig](https://www.instagram.com/oceanaukes/) | [open](https://mail.google.com/mail/?authuser=smileyesh2007@gmail.com#all?compose=thread-f:1885362198252782623%2Bmsg-a:r-3375732741677281287) |
| The Nibsmith (Daniel Smith) | dan@thenibsmith.com | [homepage top bar](https://nibsmith.com/) | A | Nib grind matchmaker with a stroke preview | Same pen, five different handwritings | [ig](https://www.instagram.com/thenibsmith) | [open](https://mail.google.com/mail/?authuser=smileyesh2007@gmail.com#all?compose=thread-f:1885362198334804044%2Bmsg-a:r864881731587254739) |
| Backyard Spice Company (Nick Casso) | Nickcasso@backyardspicecompany.com | [footer](https://www.backyardspicecompany.com/) | A | Cookout flavor builder that fills in the bundle | Veteran-owned; steak night vs chicken night | [ig](https://www.instagram.com/backyardspicecompany) | [open](https://mail.google.com/mail/?authuser=smileyesh2007@gmail.com#all?compose=thread-f:1885362199181587087%2Bmsg-a:r-2173716377470407542) |
| Moglea (Meg Gleason) | meg@moglea.com | [contact](https://moglea.com/pages/contact-us) | A | Gift and stationery set builder by budget | Hand-painted original turned into a printed card | [ig](https://www.instagram.com/moglea/) | [open](https://mail.google.com/mail/?authuser=smileyesh2007@gmail.com#all?compose=thread-f:1885362199721264540%2Bmsg-a:r6973723142325282124) |

## CHECK BEFORE SENDING

Check every flag yourself in a normal browser before you send. If a flag is not there, delete or rewrite that draft.

1. **Mushroom Adventures**, to Donald@mushroomadventures.com
   - Page: https://www.mushroomadventures.com/ → https://www.mushroomadventures.com/c-6-mini-mushroom-kits.aspx
   - **Flag:** the "Mini Mushroom Kits" menu link opens "The requested page could not be found." (HTTP 404, confirmed today).
   - **Steps:** open the homepage, hover or tap "Shop Mushroom Kits" in the top menu, and click "Mini Mushroom Kits".
   - The draft also says the large boxes and fruiting blocks open fine. To check, click one or two of them, for example "Oyster Mushroom Grow Kit Fruiting Block".
2. **Oceana Ukuleles**, to zac@oceanaukuleles.com
   - Pages: https://www.oceanaukuleles.com/store-1/concert-ticket and https://www.oceanaukuleles.com/contact
   - **Flag 1:** the "Concert Ticket" ($25, "6:30 pm July 11th 2026") still has an Add To Cart button.
     - **Steps:** hover "Store" in the top menu, click "July 11th Concert", then click "Concert Ticket".
   - **Flag 2:** the Contact Us page opens with template text: "Use the form on the right to contact us. You can edit the text in this area… by entering edit mode…"
     - **Steps:** click "Contact Us" and read the first paragraph.
   - Note: the same page also links to a different address, zmel@zpod.ca. Use only zac@, the address next to "Zac Steimle" in the footer.
3. **The Nibsmith**, to dan@thenibsmith.com
   - Pages: https://nibsmith.com/product-category/fountain-pen/visconti/kaleido/ and https://nibsmith.com/shop-2/?pa_model=m120
   - **Flag:** both pages say "No products were found matching your selection."
   - **Steps:** in the Shop / Fountain Pens menu, open Visconti and click "Kaleido". Then try Pelikan → "M120".
   - Also confirm that dan@thenibsmith.com shows in the top bar of the homepage.
   - Note: the shop is on holiday break and says email replies may take up to a week after it reopens. Sending after New Year may be better.
4. **Backyard Spice Company**, to Nickcasso@backyardspicecompany.com
   - Page: https://www.backyardspicecompany.com/localevents
   - **Flag:** the top of the page says "There are no upcoming events at this time." Further down, the first card under "Where We'll Be Next" is "Bob's Trees Holiday Market… November 21–22, 2026".
   - **Steps:** click "Local Events" in the top menu, read the first line, then scroll to "Where We'll Be Next".
5. **Moglea**, to meg@moglea.com
   - Page: https://moglea.com/
   - **Flag 1:** the Gifts menu lists "Gifts Unders $100".
     - **Steps:** open the "Gifts" menu at the top.
   - **Flag 2:** the scrolling announcement bar still says "The last day for an order to arrive before Christmas using 2-day shipping is Dec 21st." Moglea may change this bar any day. If it is gone, cut the second sentence of the draft.
   - Note: Moglea is the largest brand today (a design studio with shop@ and wholesale@ inboxes). meg@ is the address listed for "Collaborations or Custom Projects".

## Skipped / backups

- **Duplicates:** none. All 5 domains were clean in Gmail (all mail and drafts) and in the ledger.
- **Handcrafted Dog Collars** (bob@handcrafteddogcollars.com): verified, but not drafted because of the daily cap. Flags: the menu shows "GENUNIE ALLIGATOR COLLARS" and the homepage says "If your a dog owner". The owner's surname is not published. Good first pick for the next run.
- **Town Cutler:** the only personal address is heather@, a staff member, not owner Galen Garretson.
- **HellBound Sauces** (scott@): the flag needs a real-browser check.
- **The Fly Fishers:** the only address is jared@, the owner's son.
- **Pete's Kite Shop, Little Kites:** no working store on the site.
- Agents also rejected about 60 other domains (shared inboxes, webmail, or no visible flag). These are not logged.
- A third research batch was stopped once 5 drafts were ready.

## Send plan

Send by hand, at most 5 a day, 4-5 minutes apart. 24-26 Dec inboxes will be quiet, so 29 Dec or later is better, especially for The Nibsmith (on holiday break).
