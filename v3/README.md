# Daybook

A private daily spending and budget tracker in EGP. No account, no ads, no server. Works offline once opened.

## How the money works

- **Budget**: the money you can spend. The first page shows what is in it now, what you spent today, and what is left of today's allowance.
- **Savings**: money kept apart from the budget. It never counts towards the daily allowance.
- **Income** (+ button, then Income): choose how much goes to the budget. All of it, part of it, or none. The rest goes to savings.
- **Move money**: shift money between budget and savings at any time (first page, Budget tab or Savings tab).
- **Daily allowance** = (budget now + spent today - repeating bills still due this month) / days left in the month, including today. If you overspend today, tomorrow's allowance shrinks.
- Category limits (Budget tab) are optional warnings only. They do not change the budget.

## Side-by-side copy (this package)

This copy is meant to live in a folder called `v3` inside your existing GitHub Pages repository, next to your current Daybook, so the old one keeps working untouched.

- It uses its own saved data and its own offline cache, so it never changes or reads the old app's entries.
- It starts empty. To bring your entries over: in the old Daybook go to More > Download backup, then in this one go to More > Import backup > Merge.
- Address: `https://YOUR-NAME.github.io/YOUR-REPO/v3/`
- To remove it later, delete the `v3` folder from the repository.

## Install it

- **iPhone (Safari)**: Share > Add to Home Screen. Afterwards, open Daybook only from the home screen icon. On iPhone the icon and Safari keep separate data.
- **Android (Chrome)**: menu > Install app.
- **Computer (Chrome or Edge)**: the install icon in the address bar, or menu > Install Daybook.

## Automatic sync between phone and computer

Daybook can keep your devices in step through a **private repository on your own GitHub account**. No other account or server is involved.

1. On GitHub create a new repository, set to **Private**, for example `daybook-data`. Leave it empty.
2. Profile picture > Settings > Developer settings > Personal access tokens > **Fine-grained tokens** > Generate new token. Under Repository access choose **Only select repositories** and pick `daybook-data`. Under Permissions > Repository permissions set **Contents** to **Read and write**. Generate it and copy the token.
3. In Daybook: More > **Set up automatic sync**. Enter `your-name/daybook-data` and paste the token.
4. On your other device, make a second token the same way and repeat step 3 with the same repository.

After that, each device syncs when you open Daybook and a few seconds after every change. Changes from both devices are merged, deletions carry over, and nothing is duplicated. Use **Sync now** in More if you want to force it.

Good to know:
- Daybook refuses a public repository, so your spending is never public.
- The token is stored only in that browser. Delete it on GitHub any time to cut access. Tokens expire (up to a year), and Daybook tells you when to make a new one.
- Do not use the same repository as your Daybook website (that one is public).
- While sync is on, "Replace everything" on import is hidden, because the synced copy would bring the old entries back. Use Merge.
- Without sync you can still move data by hand: More > Download backup, then Import backup > Merge on the other device.

## Tips

- Enter rent, subscriptions and salary as **Repeating entries** (More). They are added on their day automatically. A repeating salary can have its own budget and savings split.
- If you already have savings, add them once as income with **None** for the budget.
- Clearing the browser's site data deletes your entries. Download a backup now and then; the app reminds you every two weeks.

## Files

`index.html`, `style.css`, `app.js` (screens), `logic.js` (budget math, merge, import checks), `sw.js` (offline), `manifest.webmanifest` and the icons.
