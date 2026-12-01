# Outreach run 2026-12-01 (Tuesday)

## Action needed

- **No positive replies, so no builds are owed.** No 48-hour clocks are running.
- **Two replies to yesterday's emails. Both said the problem we flagged was wrong.**
  - **Harold Kaplan Pottery:** Harold wrote "You are incorrect, the class is upcoming." 7 January 2027 really is a Thursday, so the flag was a mistake. You apologised the same day. I marked it `replied_negative` and added it to `do_not_contact.csv`.
  - **Bridger Forge:** Colton says the Wind River Bowie was sold elsewhere, so its price was removed. The "newsletter needs a storage option" note was only in the page source and never visible on the page. He confirmed sign-ups work. You sent a screenshot and an apology, so the thread is closed (`replied_closed`) and needs no more outreach.
  - **Lesson:** yesterday's research flagged things from page code and from dates without checking them. From today, every problem must be visible on the page as a normal browser shows it (checked with Playwright). Date-based problems are allowed only when the weekday or year provably does not match.
- **No bounces** in the last 3 days.
- **Clay Born, John H. Davis and Oyster Bamboo** were sent on 30 Nov and have no reply yet.
- **More emails went out on 30 Nov outside this pipeline.** I logged them in the ledger.
  - **Follow-ups:** to tim@roofnest.com (2 more, including one with a google.com redirect link to roofnest.com), greg@kammok.com, sabrina@wonderfold.com, paul@spotonfence.com, astoltzfus@breeollc.com, nick@roamadventureco.com, greghayes@branchfurniture.com, Country Bean and The Little Farm.
  - **New sends:** oliver@nioteas.com ("prestitide" ad typo) and joanie@konaearth.com.
  - **Rules broken:** Roofnest has now had 4 messages, and these sends push the day well past the 5-a-day cap (rule 4). Where the named addresses came from was not recorded (rule 3).
- **Git:** this run's commits went to the session branch `claude/epic-archimedes-85wzm5`. The 30 Nov run did the same. `origin/main` is still at 335edad, so merge the branch into main when convenient.

## Today's drafts (5, saved in Gmail and **not sent**)

All 5 pass `check_drafts.py`. Each one is problem-first and makes no offer. Before drafting I re-checked every problem in a browser this morning, and searched Gmail for earlier contact with each domain (none found).

| Brand | Address | Source | Offer | Tool idea | Ad angle | Instagram | LinkedIn | Gmail draft |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Three Trees Workshop (Cynthia Epp), chess and cribbage boards, MO | cynthia@threetreesworkshop.com | [contact](https://www.threetreesworkshop.com/contact) | C | Chess set builder: board + pieces + matching box/cover size | Heirloom board made by hand in Missouri | [ig](https://www.instagram.com/threetreesworkshop/) | - | r2992820522121816132 |
| Compton Woodcraft (Danielle), boards and lazy susans, Boise ID | comptonwoodcraft@gmail.com | mailto on every page | A | Gift finder by occasion/board type with live availability | Process reel of a board coming together | [ig](https://www.instagram.com/comptonwoodcraft/) | - | r-7811552542455152441 |
| BullMoose Softgoods (Wes Holland), bike bags, Somerville MA | hello@bullmoosesoftgoods.com | [contact](https://bullmoosesoftgoods.com/pages/contact) | C | Bag-size / bike-fit picker with bundle explainer | One-man shop sewing every bag | [ig](https://www.instagram.com/bullmoose_sg/) | - | r-4747211302546974537 |
| Rambler Bags (Kuba), touring bags, Scranton PA | ramblerbikebags@gmail.com | mailto on every page | A | Drop/waitlist page that separates ready-to-ship from sold out | Made in a one-human shop in NEPA | [ig](https://www.instagram.com/rambler.bags/) | - | r6432833257495455888 |
| Holy City Woods (Jen and Brett), end-grain cutting boards, VA | holycitywoods@gmail.com | [our story](https://www.holycitywoods.com/our-story) footer mailto | A | Custom board builder (size, wood, grain, groove, engraving -> price range + lead time) | "He built her a board for their anniversary" origin story | [ig](https://www.instagram.com/holycitywoods/) | - | r6080246297172227425 |

**Checker warnings:**
- **Gmail addresses:** Compton, Rambler and Holy City Woods use Gmail addresses. Each is the only address on its brand's site, linked as a mailto on every page and presented as the owners' own.
- **BullMoose:** the hello@ address appears directly under Wes's name, next to the line "BullMoose Softgoods is a one man operation".

### Problems seen (re-checked 1 Dec)

- **Three Trees:**
  - The chess set page says "Choose regular size" for the piece box and the board cover.
  - The box shows "Regular (3.25" king) (Sold Out)", so only Tournament can be picked.
  - The page doesn't say which box fits the Premium pieces (3" king).
- **Compton:** /shop/cutting-boards and /shop/cheese-boards both show "No results found", although an end-grain cutting board is listed under All. The researcher counted 7 of 14 categories empty.
- **BullMoose:** the Weekender size menu offers Small / Medium / Large / Bundle. Choosing Bundle changes the price, but nothing on the page says what the bundle contains.
- **Rambler:** /in-stock says "all items on this page are ready to ship or close to it", but 8 items show "Sold out", including the Weekender Longflaps.
- **Holy City Woods:** the FAQ's in-stock "here" link goes to /shop-online, which returns HTTP 404. The menu has no shop item.

### Full drafts (signature as per runbook)

**Three Trees Workshop** to `cynthia@threetreesworkshop.com`. Subject: The chess piece box on your chess set page
> Hi Cynthia, I was reading your chess set page and noticed it suggests choosing the regular size for the piece box and board cover, but the regular box currently shows as sold out and only the tournament size can be picked. It also wasn't clear to me which box fits the Premium pieces, though I may be missing a note somewhere. Who looks after the website for you? Happy to send a quick screenshot of what I'm seeing.

**Compton Woodcraft** to `comptonwoodcraft@gmail.com`. Subject: Empty categories in the Compton Woodcraft shop
> Hi Danielle, I was browsing your shop and noticed that several category filters, including Cutting Boards and Cheese Boards, come up empty with a message that nothing matches, even though a cutting board does appear under All. A shopper who taps a category first might think there's nothing there, though I may have caught it between restocks. Who looks after the website for you? I'm happy to send a quick screenshot.

**BullMoose Softgoods** to `hello@bullmoosesoftgoods.com`. Subject: The Bundle option on the Weekender page
> Hi Wes, I was looking at the Weekender page and noticed the size menu has a Bundle option next to Small, Medium and Large, but I couldn't find anything saying what the bundle includes. I'm guessing it's one of each, yet someone choosing between the bundle and a single size might hesitate there. Who looks after the website for you? Happy to send a quick screenshot of what I'm seeing.

**Rambler Bags** to `ramblerbikebags@gmail.com`. Subject: Sold-out bags on the Rambler in-stock page
> Hi Kuba, I was on your in-stock page, which says everything there is ready to ship or close to it, and noticed that eight of the items currently show as sold out, including the Weekender Longflaps. Since the shop link in the menu lands there, a new visitor could read it as nothing being available, though I may be missing how you intend that page to work. Who looks after the website for you? I can send a quick screenshot if helpful.

**Holy City Woods** to `holycitywoods@gmail.com`. Subject: The in-stock boards link on your FAQ page
> Hi Jen and Brett, I was reading your FAQ and noticed the answer about where to buy says in-stock boards will be "here", but that link opens a page-not-found message for me. With no shop item in the menu either, someone ready to order a board may not find where to look, though I may be missing a page you've moved. Who looks after the website for you? Happy to send a quick screenshot of what I'm seeing.

## Skipped

- **Verified backups, not drafted because of the 5-a-day cap** (ledger status `backup_verified`; re-check before using):
  - **3 Generations Jam** (Becca, Becca@3generationsjam.com): a "3 jars saves 5%" coupon banner, but about 30 near-identical jam tiles and no 3-jar gift set.
  - **Red Hen Cannery** (Maureen Foley, redhencannery@gmail.com): the homepage "buy it in person here" link returns 404. The business may be semi-dormant.
  - **Abercrombie Hot Peppers** (Jason Abercrombie, abercrombiehotpeppers@gmail.com): the featured product on the homepage is sold out, and so are 5 of the 10 products.
- **Contact form only:** Buckhorn Bags (Stefan and Cayti Blair).
- **Agency-built site:** Piedmont Provisions (heather@ verified, but the footer credits a web designer).
- **Rejected:**
  - Generic inboxes only, owner not named, or mid-size: Rockgeist, Alpine Luddites, Big Fish Woodworks, Silverwood, Morse Farm, Runamok, Blanc Creatives, and several seed companies and cookware/hot-sauce brands.
  - Closed or not a maker: Bold Lead Designs, The Birdhouse Chick, Woody's/Fat Robin, Winter Woodworks (the domain belongs to someone else).
  - Outside the US: Popov Leather.
  - The full list is in `candidates.json` and `ledger.csv`.

## Send plan

- Send at most 5 a day, by hand, 4-5 minutes apart (rule 4). Today's 5 drafts fill the cap, so **send no other outreach today**.
- Before sending, open each linked page once more. A problem that has since been fixed means delete the draft, not send it.
- **Pause the out-of-pipeline follow-ups.** Roofnest has already had 4 messages.
