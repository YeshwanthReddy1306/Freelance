# Outreach run 2026-12-02 (Wednesday)

## Action needed

- **No positive replies, so no builds are owed.** No 48-hour clocks are running.
- **No new bounces** since the last run.
- **Both human replies came from wrong flags in the 30 Nov batch.** You had already answered both on 30 Nov, so nothing is pending. Both brands are closed in the ledger.
  - **Harold Kaplan:** "You are incorrect, the class is upcoming." 7 Jan 2027 is a Thursday, so the class notice was current. You apologised. Status is `replied_negative`, and Harold is now in `do_not_contact.csv`.
  - **Bridger Forge (Colton):** the Bowie had sold externally, and the newsletter works. The "storage option" note was only in page source, which shoppers never see. You sent a screenshot and an apology. Status is `replied_closed`.
  - **Lesson applied today:** every problem below was re-checked in a real (headless Chromium) browser and appears in the visible page text. Every date was checked against the calendar.
- **More sends went out outside this pipeline: 11 brands on 30 Nov and 1 Dec, now logged in the ledger.** They are Kona Earth, Nio Teas, Holy City Woods, Rambler Bike Bags, Bull Moose Soft Goods, Compton Woodcraft, Kaki's/FnA Group, Fabula Coffee, Aloha Sunrise Granola, Granola With Love and Vyper Industrial. Problems with them:
  - **Kaki's/FnA Group:** two people at the same company (pamela@ and christinalim@) on the same day, and the brand is in Singapore.
  - **Four 1 Dec emails went out within one minute** (14:03 to 14:04 UTC), not 4-5 minutes apart (rule 4).
  - **Several subjects mention prices** ("kaki's 3 for $25").
  - **Total:** with the 5 pipeline sends on 30 Nov, about 16 went out in two days, against the 5-a-day cap.
- **Still waiting:** Clay Born, Custom-knifemaker.com (John H. Davis) and Oyster Bamboo (all sent 30 Nov) have not replied. WOLFBOX still needs its demo deployed.

## Today's drafts (5, saved in Gmail and **not sent**)

Every draft is problem-first, with no offer. Each goes to the named owner, at an address shown in the visible text of the brand's own site. All 5 pass `check_drafts.py` (see `check_report.json`). Gmail had no earlier contact with any of these domains.

| Brand | Address | Source | Offer | Tool idea | Ad angle | Instagram | LinkedIn | Gmail draft |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RiverRat Yarn (Stacey Rivera) | riverratarts@gmail.com | [homepage](https://www.riverratyarn.com/) | C | Yarn-club chooser (weight, single vs double dose, monthly cost) | Hand-dyed club box unboxing | - | - | r-5185783710702910137 |
| Burman Coffee Traders (Jon Burman) | jon@burmancoffee.com | [who we are](https://burmancoffee.com/customer-service/who-we-are) | A | Green-coffee bundle comparer: origins, process and roast notes side by side, with a build-your-own 3 lb box | Home roaster's first roast with a sampler | - | - | r-4408883551170705296 |
| F. D. Kretchman Rod Co. (Fred Kretchman) | fred@kretchmanflyrods.com | [contact](https://www.kretchmanflyrods.com/contact.html) | A | Rod-model matchmaker (water, fish, line weight, grade) plus a 2027 workshop date picker | Build your own bamboo rod in a week on the Maine coast | - | - | r-3766654405433851150 |
| South Creek Ltd. (Michael D. Clark) | mike@southcreekltd.com | [contact](https://www.southcreekltd.com/contact) | A | Custom-rod spec builder plus a pre-owned rod finder | 1,400 hand operations per rod, Lyons CO since 1979 | - | - | r-6332001973623566422 |
| Scriptorium Pens (Renée Meeks) | renee@scriptoriumpens.com | [about](https://scriptoriumpens.com/about/about-scriptorium-pens/) | A | Pen model finder: 22 models x 4 grip sizes, side-by-side silhouettes, ends in a pre-filled email order | One maker, one lathe: blank to finished pen | - | - | r-8345262262046165308 |

Open them in Gmail > Drafts.

**Checker warning, explained:** RiverRat's gmail.com address differs from the brand domain. The homepage publishes it twice in visible text as the shop's contact, and owner Stacey Rivera runs the shop alone.

### Problems seen (re-checked 2 Dec, in a browser)

- **RiverRat Yarn:** all 4 club plans on the homepage visibly carry a "Best Value" ribbon. The story text reads "Together we began our next chapter..... RiveraRat Yarn."
- **Burman Coffee:** on Bundle-Specials, the five "3 lb Bundle" cards (Dark, Decaf, Popular, Special, Tasty Value) each start "Three individual pounds, this bundle includes:" and are cut off with "…" partway through the list of coffees.
- **Kretchman:** /workshops.html reads "Workshops for 2026 ... the dates are: July 13-17th, August 3-7, and September 14-18th ... please notify us if you are interested." All three dates have passed, and no 2027 dates are listed.
- **South Creek:** /news/ shows "2025 Winter Hours: Closed Sunday and Monday", posted 6 Jan 2025. /about/ says "I welcome you to visit my shop Monday through Saturday."
- **Scriptorium Pens:** /current-inventory/ reads "SALE: Fountain Pen Day $20 off: $195 from 11/6/26 – 11/8/2026 ... Zephyr in Teal Agate". The sale ended on 8 Nov, and this is the only pen listed.

### Full drafts

All five start "Hi <first name>," and end with the standard signature (Instagram @yeshreddy07).

**RiverRat Yarn** to `riverratarts@gmail.com`. Subject: The four Best Value club tags on your homepage
> I was reading the RiverRat Yarn homepage and noticed all four club plans carry the same Best Value tag, so a knitter deciding between a single and a double dose club doesn't get much of a nudge either way. Further down, the story section also spells the name as RiveraRat Yarn, which I suspect is just a typo. Who looks after the website for you? Happy to send a quick screenshot of both.

**Burman Coffee** to `jon@burmancoffee.com`. Subject: Comparing the 3 lb green coffee bundles
> I was browsing your green coffee bundle specials and noticed the five 3 lb bundle cards all open with the same line and then cut off partway through the list of coffees, so a home roaster has to click into each one to see which origins are inside. I may be missing a page that lays them out side by side. Who looks after the website these days? I can send a quick screenshot of what I'm seeing.

**Kretchman** to `fred@kretchmanflyrods.com`. Subject: The summer workshop dates on your workshops page
> I was reading about your rod-making workshops and noticed the page still offers the July, August and September dates under Workshops for 2026, with an invitation to get in touch if interested. Someone planning a gift or a trip for next summer might not be sure whether a new schedule is coming, though I may be missing a newer page. Who looks after the website for you? Happy to send a quick screenshot of what I'm seeing.

**South Creek** to `mike@southcreekltd.com`. Subject: Two sets of shop hours on the South Creek site
> I was looking at the South Creek news page and noticed it still shows the 2025 winter hours, closed Sunday and Monday with weekday visits by appointment, while the about page welcomes visitors Monday through Saturday. Someone planning a drive to Lyons to see the rods in person might not be sure which to trust, though I may be missing a newer notice. Who looks after the website for you? I can send a quick screenshot of both.

**Scriptorium Pens** to `renee@scriptoriumpens.com`. Subject: The Fountain Pen Day price on your Pens for Sale page
> I was looking at your Pens for Sale page and noticed the Teal Agate Zephyr still shows the Fountain Pen Day price from the November 6 to 8 sale, so a shopper landing there now may not be sure which price applies. It also looks like the only pen listed as ready to ship, though I may be missing another page with current stock. Who looks after the website for you? Happy to send a quick screenshot of what I'm seeing.

## Skipped

- **Held as backups (verified by research, not drafted):**
  - **Dave Norling Fine Cane Rods** (davidrobertnorling@gmail.com): the problem is weak (11 near-identical tapers with no guidance). It is also a third bamboo-rod maker on the same day.
  - **H Sauce KC** (maggie@hsaucekc.com): the only problem is a typo ("International Flave Awards").
- **Beekind:** dropped. Doug's address is published only for beekeeping questions, and the site uses an agency.
- **No usable contact:**
  - Andor Peppers: no email and a broken form.
  - Nerd Wood Designs: owner not named.
  - Lucky Cat Soap and Finding Home Farms: hello@ only.
  - Butler Family Maple and ArtfulTea: form only.
  - Hyperkitten Tool Co.: owner not named.
  - Bull Sheath Leather, Lost Dutchman Leather, Lake Erie Toolworks, Christoph Joseph and Buffalo Bill Fold: generic inboxes only.
- **Other reasons:**
  - Black Cap Hot Sauce: no visible problem.
  - Tea Maineia: closing at the end of 2026.
  - Silverwood Wood Designs: email only on another domain.
  - Leaf Logic Tea: same business as Cozy Leaf, already contacted.
  - Maria's Sauce Co.: too large.
  - Unreachable from this session: blackburntools.com, walkemooretools.com, altonflyrods.com and Corter Leather.
- **Form messages from 30 Nov** (BackYardHive, Blum Tool Co.): still in `runs/2026-11-30/form_messages.md`, not yet sent.

## Send plan

- Send at most 5 a day, by hand, 4-5 minutes apart (rule 4). Today's 5 drafts fill that cap, so make no other sends today.
- Suggested order: Scriptorium Pens (the stale sale price is the most time-sensitive), Kretchman, South Creek, Burman, RiverRat.
