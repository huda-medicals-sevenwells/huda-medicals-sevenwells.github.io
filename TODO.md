# To do (updated Dec 4, 2026)
Rule: when a chat finishes something, move it to "Built, check on phone"; delete it once the owner has confirmed it works. Newest details are in CHANGELOG.md.

## 1. Waiting on the owner (nothing else can be built until these arrive)
1. DONE Dec 1: delivery rules (Amman Koil, Kondithope, Mannadi, Sowcarpet; free above Rs 1,000 else Rs 30; minimum Rs 500 for delivery only). Still open: delivery time, and whether the 500 m radius should be shown (areas listed instead).
2. Google sign-in and backup: Google setup DONE Nov 27-28 (client ID, Branding, published; see CHANGELOG). BUILT Nov 28 (see CHANGELOG): after upload, test on your phone in Chrome: Turn on Google backup, add something, wait, then on a second phone or after Remove my data, Turn on again and check everything comes back. Old steps, kept for reference: a Google Cloud OAuth Web client ID. Steps (do on a PC): console.cloud.google.com, new project "Huda Medicals", set up the sign-in screen (app name, owner email, External), create credentials > OAuth client ID > Web application, add the authorized JavaScript origin https://huda-medicals-sevenwells.github.io (no slash at the end), copy the Client ID (ends .apps.googleusercontent.com; not secret) and paste it in chat. Then add "Back up with Google" to My profile (Drive appDataFolder access only) to back up and restore the BK_KEYS data. Until then the WhatsApp backup in My profile is the only backup.
3. Native-speaker corrections for Tamil and Hindi: send Huda-translation-check.docx (173 lines, English / Tamil / Hindi / correction column; rebuild it from the I18N keys in index.html if the file is lost) to a Tamil speaker and a Hindi speaker. Test link: site address + ?lang=ta or ?lang=hi. When corrections arrive: edit I18N in index.html, then set LANG_SWITCH_ON=true so everyone sees the Language choice.
4. Answers for a short FAQ page: payment methods, returns, delivery area. (The header already shows Open now / Closed with hours.)
5. DONE Dec 2 (Rx marks built). Still open: about 10,600 items are 'Invalid Schedule' in the export; ask the billing software company to fill them so more items get an Rx mark.
6. Own actual stock list. Generic alternatives list (brand to generic pairs are the owner's professional call).
7. Tamil text for home.html tiles: Install App, WhatsApp Channel, Rate us on Google; Tamil for Working Hours. (index.html Tamil and Hindi are drafted, see item 3.)
8. Test Install App on a real iPhone and on Android Chrome and report what happens.
9. Written answers from the Tamil Nadu Drugs Control Department: (1) can one retail licensee supply another to fill a prescription, (2) is referring the patient to the pharmacy that has it fine, (3) is a WhatsApp availability group fine, (4) do WhatsApp ordering with prescription photos and home delivery need anything extra (e-pharmacy).
10. Optional: short medicine notes in the owner's own wording; Google Maps shop link for a Rate us on Google row in My profile (home.html already has one).
11. Older: verify licence issue date against the certificate, custom domain, WhatsApp Business catalog.

## 1b. New requests (Dec 4)
- Generic pairs for the Cheaper generic button: send the Excel again (brand, generic, purchase price, selling price). Claude fills generic-map.json and the $$ mark (by the private price rule). Only Karvol Plus to Genvol Plus is set.
- Buy a cheap .in domain (about Rs 575 first year, Rs 625 renewal plus 18% GST on domainindia.com, check at checkout) to hide the GitHub name; then point it at GitHub Pages and update the Google sign-in allowed address, links and privacy page. Saved phone data starts empty on a new address (restore from Google Drive). Owner will do it later.
- Optional: prescription photos saved on the phone for one-tap re-sending; share prompt after a first order.
- Optional: the Canva poster has a non-tappable "Start ordering" picture; the real button sits below it. Remove the picture button in Canva if it looks doubled.

## 1a. Owner to decide (Dec 1)
- Purchase-rate export from Wondersoft (item name + last purchase rate, with GST). Unlocks special price and the Generic mark for EVERY item by the private price rule (customer up to 45% off). Today only the 213 bill items have it. (Dec 4)
- About 8,300 items have no MRP in the Wondersoft list; their price stays unknown. 53 names have two different MRPs in the list and were left as before.
- Prescription discounts in public: search suggestions and the comparison box show price and % off on Schedule H/H1 generics. Check with your association or the Drugs Control office whether advertising discounts on prescription medicines to the public is allowed. If not, Claude hides price and % on Rx items and shows "Special price, ask on WhatsApp".
- 65 front-page photos still missing (list in Missing-photos.csv, file name = <id>.jpg in images/shop/).
- Tamil/Hindi: re-translate the changed lines (cart key, Categories line, offer lines) before switching languages on.

## 2. Upload, then check on a real phone (everything below is built but NOT live until index.html is uploaded)
- Wide screens (Dec 16): All categories, Quick order and search bar fixed. Check on a computer.
- Sample form pictures (Dec 17): Syrup, Drops, Powder, Liquid forms show a drawing until real photos are uploaded. Check on phone.
- Opening animation (Dec 15): now 1 s minimum. Check on phone that it feels fast enough.
- Category column (Dec 15): arrow under the All word and bottom scroll hint. Check on phone, left and right hand.
- Logo popup (Dec 15): Products & services, Partner with us, About us open as their own page inside the popup (back arrow returns); the old shop info page (home.html) is now only a redirect. Check on phone, light and dark.
- Quick order (cards now match home page) (Dec 14): lightning button opens ONE page with Frequent items, Last order, My lists, For you. The round button at the bottom right moves the chosen group to the top. Check on phone. Heart page info removed from the notes.
- Profile Back (Dec 14): open My profile > Previous orders (or My lists, or Location), tap Back: you should land on My profile, not the home page.
- Welcome popup (Dec 14): open the site on a phone that never opened it (or clear site data): after the opening screen a popup asks to accept terms, then Continue with Google (fills name, email, photo, and brings back the Google backup) or Skip for now. Check: button stays grey until the tick; sign-in works in Chrome; inside WhatsApp it only says Continue; Skip does not ask again for 7 days.
- Family patients and lists (Dec 14): Add patient now asks Relation (Self, Mother, Father...) and shows a letter circle; open a saved list > Edit: 'Who is this list for?' (+ New adds a patient); the list card shows 'For Mom (Mother)'; Add all to cart then makes the cart for her/him. Check on phone. Real photo upload NOT built (needs a server or Google Drive).
- Step-by-step cart (Dec 13, live after upload): add medicines, open the cart: bar at the top Cart, Delivery, Review (with an Rx medicine: Cart, Patient, Delivery, Review). Check: Continue and Back, phone Back goes one step back; Patient step: Choose or add patient (name, Male/Female/Other, age in years or months), doctor name; Delivery blocks until an address is added (not for pickup); Review: Rx box asks to send the prescription on WhatsApp (or show at the shop for pickup only), Send is blocked until chosen; the WhatsApp message shows Patient, Doctor and Prescription lines.
- My lists and Upload file (Dec 12 evening): open My lists (My profile > My lists): i button beside Saved lists shows the text; each list has its name with Edit beside it and the medicines in one row that slides sideways; Add all to cart under the row; Wishlist has no delete button. Tap Send (bottom bar) on both the shop page and the info page (home): the last button says Upload file; on the shop page it asks first. Info page (home.html) still has the big buttons without the ask-first pop-up: owner to say if it should match.
- Send pop-up and All circle (Dec 12, later): tap Send in the bottom bar: four small buttons in a row; tap each: a confirm pop-up shows (Call now / Open WhatsApp / Open email) and Not now closes it; check Call really dials and Email opens your mail app; same in the logo drop-down (Call, Message, Email). Scroll the category column up and down: the All circle stays solid, nothing shows behind it. Owner asked for a Gmail icon: not drawn (plain envelope used); if wanted, the owner can add his own icon file to the repo and Claude will place it.
- Updates tab (Dec 12): upload index.html and updates.json. Check: the dot on the bell shows on a phone that has not opened it; open the bell: Updates tab first, pinned Shop timing at the top, offer and delivery cards; dot goes away; after the owner adds a news line (new id) in updates.json the dot returns and only that card says New; "See the offer" opens Offers; Dark mode readable. Owner to check the three starter lines are correct (timing 4 PM to 12 AM, offer, delivery areas). To add news: edit updates.json on GitHub (pencil icon), copy one block, new id, commit.
- Owner's Dec 11 upload (Previous orders page, Saved lists page, Wishlist sheet on the shop-card heart) is in the repo but not described in CHANGELOG in detail; ask the chat that built it, or the owner, to confirm it works.
- Form + strength rows on shop cards (Dec 5): products with 2+ forms show a Form row (Tablet / Syrup / Drops...) above the Strength/Size row. Forms are in shop-products.json `forms` (I chose them from market knowledge, PLEASE CHECK): Dolo = Tablet 500/650/1000 mg + Syrup 60 ml; Calpol = Tablet 500/650 mg + Syrup 60 ml; Zincovit = Tablet, Syrup 200 ml, Drops 15 ml; Gelusil MPS = Tablet, Liquid 200/400 ml; Electral = Powder 4.4/21.8 g, Liquid 200 ml. Tell me other products that need forms. Cart names read like "Zincovit Syrup 200 ml". Dolo 650 no longer shows Rx (owner decision; the software lists it as Schedule H).
- Dec 4 uploads: index.html, home.html, privacy.html, offer-poster.webp, generic-map.json (delete the old offer-poster.png). Check on a phone: Offers page shows the Canva poster; profile top (avatar, name, Edit profile page, Fill from Google asks the email permission once), text size and appearance icons (try Dark on every page: product cards, search suggestions, lists, location page, cart); Sort sheet and category bar hiding; Karvol Plus Cheaper generic button; home.html sections and open/closed line; sticky header with search after scrolling.
- Switch to generic (Dec 2): search Allerzine, pick it, tap "Switch to this": list shows the generic with "Instead of ALLERZINE TAB"; WhatsApp has a "Switched from" line. "Not now" closes the box.
- Recent searches (Dec 4): tap the empty search box: Recent searches chips (tap to search, Clear all) and Previously ordered items cards with + to add. Needs one search picked, and one sent order for the cards.
- Cheaper generic mark (Dec 4): search Pansure, Cetiriz, Allerzine: green Cheaper generic mark shows; Rantop Syp, Pantozee (capsule) must NOT show it. Tap one: comparison box opens. Wondersoft MRP is only current for items with stock, so catalog prices stay hidden.
- MRP and marks (Dec 4): search Thyronorm 88, Dolo 650, Cotton: Branded / Special price / Daily needs marks show; check a few MRPs against your strips.
- Catalog tidy (Dec 3): search a few medicines (Dolo, Cinnarizine, Telma) and check names look right, front-page cards still show names, photos and prices, and Generic name lines look fine. Tell Claude any name that looks wrong.
- Rx marks (Dec 2): search Dolo 650, Amlong 5, Azithral: Rx badge shows; add and send: message has [Rx] and cart shows the prescription note. Medicines marked 'Invalid Schedule' have no badge.
- New offer (Dec 1, LIVE): flat 10% + 5% cashback on branded, generics up to 45% off. Check a few card prices (e.g. Telmevas 40 now ₹40, Afenak MR ₹69) and the Offers poster.
- Back to exit (Nov 30, LIVE): tap anything, press Back: "Press Back again to exit"; Back again closes. Check in Chrome and in the installed app. Known limit: Back pressed before any tap closes at once.
- Special prices (Nov 29, LIVE): check a few front-page prices against your bill; search Telma 40 and check the comparison box; cart shows Generic / Branded marks and the key; WhatsApp shows "₹X each (special price)". Next bill: send it and Claude reruns bill_prices.py (needs the earlier bill files too, or the current special-items.json).
- Sizes (Nov 29, LIVE): size boxes on shop cards; choose a size, Add, check cart and WhatsApp show e.g. "Volini Gel 75 g"; two sizes of one product = two cart lines. Check the size lists in shop-products.json ("sizes", "def") and tell Claude any to add or remove. No prices show anywhere: when all prices are checked, set SHOW_PRICES=true in index.html.
Upload index.html (logo-mark.png must already sit next to it; if the logo button shows "HM" the file is missing). Upload home.html too if the Nov 23 profile-list version is not live. Then make one real test order on your own phone (Reorder and the refill line need one saved order). WhatsApp keeps old link previews: test with ?v=2 added to the link.
- Search and camera: search bar with mic and camera; camera opens the Huda WhatsApp chat with a prefilled line; mic message if the browser has no voice search (likely inside WhatsApp's browser); category chips stay visible while typing.
- Saved lists page (My profile > My lists): lists with refill reminder (28+ days, amber dot). Back closes the page.
- Cart: Buy later, Save to list, Save all to a list, order note, call button, privacy line, Rx note, floating Cart and Offers buttons not hiding Add buttons or the last card. Pickup or delivery choice (pickup hides the address and the message gets an Order type line). Monthly refill tick (message gets a Refill reminder line; tick clears after sending). "Where is my order?" on the last order card opens WhatsApp with the request number.
- WhatsApp message: bold title with request number (#DDMM-n), numbered bold medicines with quantity and [Rx], italic notes, Name, Phone, Deliver to. Check bold and italic show correctly.
- Header and profile: logo button opens shop info; profile button opens My profile. Back closes profile, cart, lists, offers and location pages.
- My profile additions (Nov 26): Text size (check nothing is cut off at Extra large: header address, category chips, cart rows, poster, floating buttons); Share with family; Install App row (Android Chrome shows the browser prompt; iPhone Safari shows the 3-step guide; WhatsApp's browser says open Safari; nothing shows once installed); Backup (back up, then restore on a second phone or after clearing); Remove my data.
- Saved catalog copy: open once online, switch on airplane mode, open again; suggestions should still work.
- Open/Closed line: now on home.html (dot and "Open · 4 PM – 12 AM" or "Closed · opens 4 PM"; TEMPORARY hours: when normal hours return set OPEN_H 6, CLOSE_H 23 in index.html and home.html, and fix the Working Hours row). Offers: flat 10% + 5% cashback* on branded, generics up to 45% + 5% cashback*.
- Location page: add an address, select it, send and read the message; reload keeps it. Location prompt on open only when no address is saved.
- Speed on slow data (battery saver or 3G): "Loading medicine suggestions..." line, and a Try again message if loading fails.
- Quick add shop photos: 24 of 25 uploaded; check each card's reference price against shop-products.json.
- home.html (Nov 23): rows open, About screen, Back, Tamil toggle, Install App row only when installable.
- Tamil and Hindi (switch is OFF): test links ?lang=ta and ?lang=hi on a phone; check that nothing is cut off with the longer text.
- Link preview: og-image.png must exist in the repo root. noindex was removed from index.html (Nov 25); Google can take days or weeks to list it.

## 3. Ready to build once the data arrives
- Proper categories and composition with strength for the 27,500 items without composition: needs indian_medicine_data.csv again (Dec 3). Not built.
- Rx stars in search and cart (needs the schedule column); prescription reminder in the cart; decide whether to hide cheaper options for any item the owner does not want substituted.
- Cheaper-generic suggestions by brand: button and generic-map.json are BUILT (Dec 4, one pair); more pairs need the owner's Excel. "You might also like", non-prescription only.
- Delivery time line in the cart (needs delivery rules). FAQ page (needs answers). Back up with Google (needs client ID).
- Real products.html from the owner's stock list, then link it.
- Optional: spot-check about 990 duplicate merges matched on brand alone and about 470 where compositions differ; owner review of about 4,500 flagged compositions (customers never see these).

## 4. Later (decided, not started)
- Free online doctor consultation for customers who have no prescription (through an online service). Check telemedicine rules first.
- home.html contact pop-up still has the old big buttons and no ask-first pop-up: ask the owner if it should match index.html.
- Hide the repo and GitHub name: owner prefers buying a cheap .in domain (see 1b); alternative: host on Cloudflare Pages (free, pages.dev address, private repo works). Steps: free Cloudflare account, connect the repo, pick a project name, test, print new QR codes. Only then make the GitHub repo private (on the free plan that takes the github.io site offline and breaks old QR codes). Confirm the free terms at signup.
- Use the Wondersoft and formulary data in the prescription advisor app (private repo): settle which fields it needs, and whether it loads the public reference-catalog.json or keeps a private copy. Optional one-way link from the advisor page to the QR page.

## 5. On hold
- Pharmacy Network page, pending the regulator answer (item 9 above). If revived: referral-style ("who has this for a patient?"), not stock transfer.
- Server-side photo upload and order dashboard (decided to stay WhatsApp-first; if revisited, settle the e-pharmacy position and DPDP duties first, core obligations from 13 May 2027).
- Skipped because they need a server: pill reminders by push, live order tracking, doctor or lab booking.

## Built, check on phone
- PC view: one top row (+ Send, search, title, bell, cart); All items on top and round All at bottom of the column (Dec 26)
- PC view: Send/Cart always visible, column scrolls separately, buttons hug the products (Dec 25)
- PC view: right category column, Send and Cart in the search bar, Sort bottom-left (Dec 24)
- PC view: round All button opens the full categories page (Dec 24)
- Dec 17: Home and Categories are one bottom button (house icon on other pages, grid icon at home opens All categories; All items tile added; no All circle on phones).
- Dec 17: Quick order has a Buy later group; "For you" renamed Suggested (now also uses searches).
- Dec 17: Floating Sort and category buttons at the bottom of the home page; yellow Upload file button.
- Dec 17: No i button; category/Sort pop-ups close on second tap; brain hand button mirrors floating buttons, Quick order button and bottom bar.
- Dec 18: Cart 1/2/3 + Buy now tabs, tick-and-tap and long-press drag to move items, minus at 1 deletes with Undo, new cart header location chip. Check drag on a real phone.
- Dec 18: tick highlights movable tabs; Suggested sheet on the Review step (swipe up for more).
- Dec 20: Cart header: tabs + steps in the header, Back left, Next/Submit right, pop-up says Send to WhatsApp; empty Cart 2/3/Buy now grey; no move to Cart 3 until Cart 2 has items. Check on phone, also with big text size and Rx cart (4 steps).
- Dec 20 (2): Cart name pill in header on steps 2-3; i button by tick-all box replaces the tip bar. Check on phone.
- Dec 21: PC view: category icons no longer hidden under search bar; Send and Cart buttons off the edge (phone and PC). Check on phone and a computer.
- Dec 21 (2): PC view: narrower search bar; All items and Sort in the right margin above Send and Cart (pop-ups open to the left). Check on a computer and a phone.
