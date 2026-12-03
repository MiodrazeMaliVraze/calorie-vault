# Vault — notes for Claude

Read-only calorie-vault dashboard (PWA), hosted on GitHub Pages from `main` (repo root). Same pattern and same Firebase project (`life-todo-334bf`, email/password Auth) as `life-todo`. This repo is **public**: never commit personal data (weights, meals, targets). Everything shown comes from Firestore.

## Files
- `index.html`: the whole app (CSS, classic script for UI and vault arithmetic, module script for Firebase).
- `sw.js`: offline cache. **Bump `CACHE` (`vault-vN`) on every change** and set `APP_VERSION` in `index.html` to the same N (shown at the bottom of the Vault tab).
- `manifest.json`, `icon-*.png`: home-screen install.

## Data (written by the private `calorie-vault-data` repo's sync job; the app never writes)
- `users/{uid}/vault/state`: `{ vault:{startDate,startWeight,goalWeight,kcalPerLb,size,projectionKcalPerDay?}, targets:{phase,note,training,rest}, week:{goalKcal,walkKcalPerMile}, weighIns:[{date,lb,note,scale?,placeholder?}], adjustments:[{date,kcal,reason}], updatedAt }`
- `users/{uid}/vaultDays/{YYYY-MM-DD}`: `{ date, dayType, status, target, intake, burn:{conservative,low,high,watch}, meals:[{time,name,detail,kcal,protein,fat,carbs}], training:[{time,name,detail,kcal}], next?:{name,detail}, note }`

## Vault rules
- Withdrawal for a day = `burn.conservative − intake.kcal`. Positive lowers the vault; negative (a surplus) raises it.
- `status`: `open` (in progress, shown but not counted), `provisional` (day over, estimate counted, awaiting final watch data), `closed` (final).
- `adjustments[].kcal` is a scale true-up: positive takes more out of the vault, negative puts calories back.
- Finish date shows from the first counted day. When `vault.projectionKcalPerDay` is set in the state (owner's choice, Dec 3, 2026: 1,000 a day), it is the last counted day plus balance ÷ that figure, labelled "at 1,000 a day". Without it, it uses the average of the last 14 counted days and is labelled rough until 7 days are in. The Trends tab still shows the real average.

## Cards (v4, Nov 28, 2026)
- **Today** (Vault tab, under the dial): four stacked rows (calories, protein, fat, carbs), each with eaten-of-target, what's left and a progress bar (owner's choice, Nov 29, 2026: no big tiles, no tiny one-line macros; only calories turn red when over), projected withdrawal, and `next` ("Next up") when the day file has one. Titled "Today" only when the latest day is the device's date.
- **This week** (Vault tab): Mon–Sun withdrawals against `week.goalKcal`, including the open day's estimate. The pace mark is goal × days elapsed ÷ 7. When behind and the day is open, the gap is turned into walking miles with `week.walkKcalPerMile` (hidden above 10 miles). Without `week.goalKcal` it shows totals only.
- **Scale against the vault** (Trends tab, one-line verdict under the weigh-in on the Vault tab): for each real weigh-in, predicted weight = start weight − everything taken out before that morning. Both lines are 7-day averages over the same mornings. `placeholder: true` weigh-ins are ignored everywhere; `scale: "away"` readings are drawn hollow and flagged in the note. Gap under 1 lb reads "In step".

## Mobile constraints (owner uses an iPhone home-screen icon)
- Zoom disabled; inputs 16px; status bar style `default`; body is `user-select: none` except inputs.
- Fonts are iOS system faces (DIN Condensed, Bodoni 72, Avenir Next) so nothing loads from the network.

## Workflow
- Local preview without Firebase: define `window.VAULT_DATA = { state, days }` in a script before the app scripts.
- Test at iPhone SE and iPhone 13 sizes with Playwright. Commit, push to `main`; Pages redeploys in 1–2 minutes.
