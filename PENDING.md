# Pending updates (open work only)

Two files, always together:
- `pending.patch` = ONE diff holding ALL pending code changes (today: index.html only).
- `PENDING.md` = this file: what each change does, how to apply, how to test.

Base: repo `main` as of Dec 10, 2026 = index.html 373,432 bytes (already includes the cart tabs row and the Quick order rename, both live).

## How we work
1. New update: Claude downloads the repo's index.html, applies `pending.patch`, makes the new change, rebuilds `pending.patch` as one diff against the repo file, and adds an entry below.
2. Both files are handed over after every update.
3. When changes go live: finished entries are deleted from this file and `pending.patch` is rebuilt against the new repo file (empty when nothing is pending).
4. If the repo changed since the base, Claude applies by intent (anchors below), not by line numbers.

## For Claude: apply
`patch -p1 --dry-run < pending.patch` (index.html in the current folder), then without `--dry-run`. Then `node --check` on the inline scripts and a jsdom test before handing over.

## Pending entries

### 1. Quick order > Lists tab shows plain cards (Dec 10) - built, not yet uploaded
What: no more list folders (Mother, Father), item counts or "Add all to cart". The Lists tab is one grid of home-style cards (photo, name, + button, red minus that removes the item from its list). An item that sits in two lists shows once. A "Manage lists" button (with icon) stays on top. It now shows even when there are no lists yet.
Anchors: `renderReorder()` `roSort === 'lists'` branch and the `g.innerHTML = ...` line.
Test: Quick order > Lists with 2 lists; tap + and minus on a card.

### 2. Bill & order info: patient address only, typed directly (Dec 10) - built, not yet uploaded
What: the Address part of the Bill & order info sheet now shows the fields straight away: address box, short name box (with Home / Office / Mom chips), and a "Use a saved address" dropdown on top (when addresses exist) that fills the two boxes. Billing address is gone (chips, checkbox and the "Billing address" line in the WhatsApp message). The patient address is required for Home delivery, not for Pick up. A new typed address is saved to the saved-address list and becomes the selected location; an unchanged saved address or a duplicate of one is reused (max 10 addresses, clear message if full). Old saved info with billing fields is ignored.
Anchors: `getInfo`, `paintOiAddr` (new), `oiUse`, `oiLbl`, `oiNorm`, `openInfo`, `saveInfo` address block, `sendRequest` (`pAddr`, removed `bAddr` and the billing line), HTML label "Patient address", removed CSS `.oi-same`.
Test: cart > Fill bill & order info: empty address blocks Save (delivery); pickup allows empty; pick saved fills both boxes; type new + short name saves; send message shows "Deliver to patient" and no billing line.

### 3. Look and feel, pass 1 (Dec 10) - built, not yet uploaded
What: (a) Quick order bottom tabs (Frequent, Last ordered, Lists, Most searched) use the same icon-in-circle look as the cart tabs, each with its own colour; (b) Send via WhatsApp, Save and Add-all buttons share one primary style (46 px, soft shadow, press effect); (c) Manage lists and Edit are outlined 12 px buttons; (d) Home delivery / Pick up at shop chips have a truck and a bag icon.
Not done yet (needs the owner's pick): bottom bar icons and labels, header/logo buttons, product card buttons, the Profile page rows. Send screenshots of the ones that look worst.
Anchors: CSS block "Look and feel pass 1" before `.ro-manage{`, `#cartTabs .ct-ic, .ro-tabs .ct-ic`, roTabs markup (`<span class="ct-ic">`), `fu-delivery` / `fu-pickup` buttons.
Test on phone: text size XL, Dark mode, tabs fit on a 360 px screen.

## CHANGELOG text to paste when applied (top of Dec 2026)
- Dec 10: Quick order > Lists shows plain home-style cards (no list folders, no Add all). Bill & order info: the patient address is typed directly (address and short name boxes) with a Use a saved address dropdown; billing address removed; patient address required for delivery only; a new address is saved to the list. Look and feel pass 1: Quick order tabs use icon circles like the cart tabs; shared primary and secondary button styles; delivery and pick-up chips have icons. Tested in jsdom; node --check OK. Built, NOT live.
