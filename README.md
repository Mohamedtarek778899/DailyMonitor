# Daybook

A private daily spending and budget tracker in EGP. No account, no ads, no server. Works offline once opened.

## How the money works

- **Budget**: the money you can spend. The first page shows what is in it now, what you spent today, and what is left of today's allowance.
- **Savings**: money kept apart from the budget. It never counts towards the daily allowance.
- **Income** (+ button, then Income): choose how much goes to the budget. All of it, part of it, or none. The rest goes to savings.
- **Move money**: shift money between budget and savings at any time (first page, Budget tab or Savings tab).
- **Daily allowance** = (budget now + spent today - repeating bills still due this month) / days left in the month, including today. If you overspend today, tomorrow's allowance shrinks.
- Category limits (Budget tab) are optional warnings only. They do not change the budget.

## Put it online or update it (GitHub Pages)

First time: create a repository, upload all the files in this folder, then Settings > Pages > deploy from the main branch.

Updating: back up first (More > Download backup). Unzip the new download. In your repository choose Add file > Upload files, drag the files from inside the unzipped folder (not the folder itself, and not the zip), keep the same names so they replace the old ones, then Commit changes. Wait a minute or two for GitHub Pages to finish, then open the app. A "Daybook was updated" message with a Reload button appears. Your entries stay, because the app address does not change.

Files to upload for an update: `index.html`, `app.js`, `logic.js`, `style.css`, `sw.js`. The icons, `manifest.webmanifest` and this README do not change.

## Install it

- **iPhone (Safari)**: Share > Add to Home Screen. Afterwards, open Daybook only from the home screen icon. On iPhone the icon and Safari keep separate data.
- **Android (Chrome)**: menu > Install app.
- **Computer (Chrome or Edge)**: the install icon in the address bar, or menu > Install Daybook.

## Use it on phone and computer (manual sync)

1. More > **Download backup** on the first device (or **Share backup** on a phone).
2. Open the file on the other device: More > **Import backup** > **Merge with this device**.

Merge keeps the newest version of every entry, carries deletions over, and never creates duplicates, so you can do this in both directions as often as you like. Category limits come from whichever device changed them last. "Replace" throws away what is on the device and uses only the backup.

## Tips

- Enter rent, subscriptions and salary as **Repeating entries** (More). They are added on their day automatically. A repeating salary can have its own budget and savings split.
- If you already have savings, add them once as income with **None** for the budget.
- Clearing the browser's site data deletes your entries. Download a backup now and then; the app reminds you every two weeks.

## Files

`index.html`, `style.css`, `app.js` (screens), `logic.js` (budget math, merge, import checks), `sw.js` (offline), `manifest.webmanifest` and the icons.
