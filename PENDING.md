# Pending updates (open work only)

Two files, always together:
- `pending.patch` = ONE diff holding ALL pending code changes (today: index.html and home.html).
- `PENDING.md` = this file: what each change does, how to apply, how to test.

Base: repo `main` as of Dec 10, 2026 (commit 9e20d7b): index.html 375,701 bytes, home.html 49,712 bytes. The three Dec 10 entries (Quick order Lists cards, Bill & order info patient address, Look and feel pass 1) are live and were removed from this file.

## How we work
1. New update: Claude downloads the repo's files, applies `pending.patch`, makes the new change, rebuilds `pending.patch` as one diff against the repo files, and adds an entry below.
2. Both files are handed over after every update.
3. When changes go live: finished entries are deleted from this file and `pending.patch` is rebuilt against the new repo files (empty when nothing is pending).
4. If the repo changed since the base, Claude applies by intent (anchors below), not by line numbers.

## For Claude: apply
`patch -p1 --dry-run < pending.patch` (index.html and home.html in the current folder), then without `--dry-run`. Then `node --check` on the inline scripts and a browser test before handing over.

## Pending entries

### 1. Huda Medicals menu, bell page, 5-action Send pop-up, footer (Dec 11) - built, not yet uploaded
What (index.html):
- The "Huda Medicals" name in the top bar opens a small drop-down: Products & services, Partner with us, Stay connected, About us. Each opens that section of home.html (`home.html#services`, `#partner`, `#stay`, `#about`).
- The + (upload) button at top left is now a bell. It opens a Notifications page with an Offers section (poster, 10% + 5% cashback, up to 45% + 5% cashback, note). An orange dot shows until the page is opened once (`NOTIF_VER` in the script: change it to show the dot again for new offers).
- The Send button pop-up now has 5 buttons: Call, Message (WhatsApp), Email, Locate us (map), Upload Rx.
- Footer text: the "We'll reply on WhatsApp..." line is removed; it now reads Huda Medicals - Seven Wells, Chennai, then the Qur'an 26:80 verse.
What (home.html):
- Main list is now: Products & services, Partner with us, Stay connected, About us. The Offers row, the Contact us row and the separate "More" card are gone (offers are in the bell page, contact is in the Send pop-up).
- Partner with us: the four rows are plain text now; one "Get in touch" button opens a pop-up with Call, Message, Email.
- Stay connected: Install our app (only shows where the browser allows install), Share app, Save contact, Customer feedback (WhatsApp message), Rate us on Google, Follow our WhatsApp channel. Facebook and Instagram "Coming soon" rows removed.
- About us (new): address, both licences, privacy policy. The same lines are removed from the page footer, which keeps the name and the verse.
- The Send button in the bottom bar opens the same 5-button pop-up. Old `#contact` links open that pop-up.
Anchors: index.html `wmMenu`, `toggleWm`, `notifPage`, `markNotifSeen`, `ctOv`, `footer-note`; home.html `SV_IDS`, `openCt`, `sv-about`, `sv-partner`, `sv-stay`, `ctOv`.
Test: tap the name (menu opens, tap outside or scroll closes it); bell opens offers and the dot goes; Send shows 5 buttons; home.html#partner > Get in touch shows 3; home.html#about; hours text still shows on the shop card.

## CHANGELOG text to paste when applied (top of Dec 2026)
- Dec 11: The Huda Medicals name in the top bar opens a menu (Products & services, Partner with us, Stay connected, About us). The top-left + button is now a bell with an Offers page and a new-offer dot. The Send pop-up has Call, Message, Email, Locate us and Upload Rx. Footer shows the Qur'an 26:80 verse. home.html: Offers and Contact rows removed (moved), Partner with us has one Get in touch button (Call, Message, Email), Stay connected holds install, share, save contact, feedback, rate us and the WhatsApp channel, new About us page (address, licences, privacy). Built, NOT live.
