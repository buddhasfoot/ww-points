# WW Logger — WW SmartPoints Tracker

**Live site:** https://buddhasfoot.github.io/ww-points/ (GitHub Pages — push to `main` to deploy)

A phone-first web app that tracks **Weight Watchers SmartPoints**. It **saves your data automatically** on the device and installs as an **iPhone home-screen web app** ("Add to Home Screen") — no account, and nothing is ever sent anywhere.

- Tells you your **daily and weekly** points allowance — the estimate replicates the [calculator.now Weight Watchers calculator](https://calculator.now/weight-watchers-calculator/) formulas (23 base + sex/weight/height/age/activity/breastfeeding adjustments − zero-point category reductions, floor 23; the weekly allowance is a fixed **35** extra points). Manual override is always available.
- **Calculates SmartPoints for any food** from its nutrition label.
- **Searches 14,000+ USDA foods** (bundled, on-device) that **fill in and calculate points automatically**; manual entry is always available as a fallback.
- **Logs real portions** — an **amount selector** (grams, ounces, tablespoons, teaspoons, cups) and a **servings** multiplier scale a food's points to what you actually ate.
- **Builds recipes** — a list of ingredients (by weight or volume) becomes a total and **per-serving** points you can log in one tap.
- **Scans barcodes** — a 📷 button on the add-food and recipe sheets opens a camera scanner (**ZXing**, offline-capable) that looks up products on **Open Food Facts** by EAN/UPC code and finds calories, saturated fat, sugar, and protein automatically. It scans **live** as you point the camera (first hit wins), or tap **“Scan frame”** to decode a single still (with a thumbnail so you see exactly what was read); manual barcode entry works when offline. The scanner is a pure input: on a hit (or a miss/offline) it hands off to the one shared **Add food** form — pre-filled with the looked-up macros and the product's published serving size, ready to adjust, log, or **save as a reusable food**. From the recipe sheet it instead pushes the scanned item in as one serving-based ingredient.
- **Finds recipes fast** — a **📖 Recipes** tab in the Foods section lists every recipe you've built, and a **★** star marks your favorites so they float to the top of the list.
- **Subtracts** food points from your daily budget and shows what's **remaining**; if a day goes over, the excess is covered by that day's activity points first, then by the weekly pool.
- **Plans your goal** — with a target weight + by‑date, it works out the **daily and weekly points you need** to get there (deficit math: 1 kg ≈ 7700 kcal, Mifflin‑St Jeor maintenance, points converted at the rate implied by your daily estimate — a normal-pace goal comes out at ≈ your current estimate), warns on unsafe paces, projects when you'd hit the goal at your current target, and can apply the number as your daily target in one tap.
- **Earns exercise (activity) points** — (weight kg × intensity × minutes) ÷ 20, rounded to the nearest 0.5 (Light ×0.03 · Moderate ×0.06 · Vigorous ×0.10; anything ≥10 min earns at least 1) — added to the day they're earned; up to 4 unused points roll into the weekly pool.
- **Picks the start day of your points week** (defaults to Monday, changeable).
- **Navigates days** on the Today tab — step back or forward, or jump to today, to log to or review a past day.
- **Views past weeks** — a bar graph of your weekly totals, with dates.
- **Configurable trend ranges** — the trend charts span **days, weeks, months, or years**, as many periods as you like.
- **Checks in your weight**, charts it over time, and tracks progress toward a **goal weight** — plus **BMI** and **ideal-weight** calculators.
- **Weekly weight check-in reminder** — a dismissible banner that appears from the day your week starts until you log that week's weight (one tap takes you to *Log weight*). Turn it on/off in the *You* tab.
- Ships with the **official WW ZeroPoint Foods list** (14 categories, 300+ foods) and lets you add your own. **Non-starchy veggies are always in; you can pick 5 more groups** (6 total) in *Zero-point foods in your plan* (You → Estimate my target): checked groups log at 0 pts and lower your daily target (WW's eight by their published amounts, the last four — avocados, corn & popcorn, fish & shellfish, potatoes — by 1 each); unchecked groups log at **looked-up USDA points** instead — every curated food is matched against the bundled database and priced with the same formula, re-priced live as you change your picks. **Non-starchy veggies earn points:** every serving logged adds **+1 pt to your daily budget**.
- **Reminds you to back up** — an optional weekly popup can auto-write a copy of all your data to a folder, so a new device or a cleared phone loses nothing.
- **Saves automatically** to your device on every change; **Save to folder** also writes a portable copy to **`ww-logger.json`** so copying the folder (or *Load from folder* / *Import*) moves everything to a new device.

---

## Use it as an iPhone home-screen web app

For the app to **save automatically**, **install to your home screen**, and **use the camera for barcode scanning**, it has to be open over **HTTPS** (or `localhost`). A `file://` open won't install, won't keep your data, and won't grant camera access — so host the folder once. You can still enter barcodes manually on `file://`, but the camera scanner needs a secure context:

1. **Host the folder over HTTPS.** Any static host works: GitHub Pages, Cloudflare Pages, Netlify, Vercel, Surge, or a local tunnel. Upload the whole `ww-points` folder as-is and open the resulting `https://…/` link in **Safari**.
2. **Add to Home Screen.** In Safari, tap the **Share** button → **Add to Home Screen**. It installs as **WW Logger** with its own icon and opens full-screen.
3. **Use it.** Every change **saves itself to the phone** the moment you make it — close the app and reopen it and everything is still there.
4. **Install hint.** On first open, a small **"Add to Home Screen"** hint appears near the top. On iOS it tells you to tap **Share → Add to Home Screen**; on Android it offers an **Install** button. Dismiss it with the **×** and it won't come back.

> **Why HTTPS?** iOS keeps each web app's data (its `localStorage`) per origin, and only a secure origin installs as a real home-screen app. `file://` is a different, non-persistent origin, so an open-from-file copy won't save or install. **Host once, then it just works.**
>
> **Note on iOS:** the phone can clear data for an app it hasn't opened in a long time (about 7 days inactive, or in low-disk situations). Use the app regularly, and keep a **Save to folder** copy as a backup.

### Try it on a computer, or open the file directly

- **On a computer** — double-click `index.html` in Chrome, Edge, or Safari, or host the folder over `http://localhost`. It runs the same way and auto-saves to that browser.
- **Open the file directly** (`file://`) — it runs and lets you log everything, but a `file://` origin won't install as a home-screen app and may not keep your data between sessions; use it for a quick look, host it to keep data.

### Moving your data to a new device

Your data auto-saves on each device. To carry it to a new phone:

- **Save to folder** — writes a portable copy to **`ww-logger.json`** (on Safari/iPhone it downloads the file — drop it back into this folder to keep it there; on Chrome/Edge it writes into the folder directly).
- **Load from folder / Import** — on the new device, after hosting it the same way, *Load from folder* (or *Import* the `ww-logger.json` you copied) reads that copy back in.
- **Automatic first run:** on a device that serves the folder over http/https with no saved data yet, it loads `ww-logger.json` automatically the first time.
- **The "Last saved" line** shows the last time your data auto-saved to the device.

---

## The formula

SmartPoints (WW 2015–2021), the same formula your reference calculator uses:

```
SmartPoints = max( 0,  round( 0.0305·Calories + 0.275·SatFat + 0.12·Sugar − 0.098·Protein ) )
```

- **Calories** raise points (~33 cal ≈ 1 pt).
- **Saturated fat** raises them most (~4 g ≈ 1 pt).
- **Sugar** raises them (~8 g ≈ 1 pt).
- **Protein** *lowers* them (~10 g ≈ 1 pt).

Round to the nearest whole number; minimum 0.

### Daily / weekly target

WW assigns each member a personal daily target (there's no public formula). This app offers:
- an **approximate calculator** (sex, age, height, weight, activity, goal) — clearly labeled an *estimate*, and
- a **manual override** (enter your own daily / weekly numbers, e.g. from your WW app).

Weekly pool = `35 + daily carry-overs − daily overages`. The 35 is a fixed weekly allowance; a day that comes in under budget rolls up to 4 of its unused points into the pool, and a day that goes over draws its excess from the pool. Everything resets when the week starts. Only days that are **fully in the past** feed the pool — today and future days don't contribute carry-over or overage until the day is over, so a half-finished today never touches the weekly number.

### Exercise (activity) points

Earned from a session's minutes and intensity, using the activity-points formula from the
iCalculator Weight Watchers calculator (`health.icalculator.com`):

```
Activity Points = round( minutes × intensity ÷ 60 )
```

- **Intensity:** Light = 1, Moderate = 2, Vigorous = 3 (a brisk walk ≈ Moderate/3).
- Points are **added to the day they are earned** — they live on that day's budget and expire at day's end. Up to **4 unused points** (daily + activity − used) roll into the **weekly pool** instead of the next day.

---

## 0‑point foods

The list is a **representative** compilation of common WW 0‑point foods (whole fruits, non‑starchy vegetables, lean proteins, water/coffee/tea, etc.). WW's official 0‑point list is longer and food‑specific, and some items can differ by plan/edition. **Use it as a guide and verify exact values in the WW app.** You can also add your own 0‑point foods.

---

## Search foods (USDA database)

Type in the search box to query a **bundled USDA food database** (~14,000 foods, from the USDA SR Legacy + FNDDS release). Matching foods appear under a **"Food database · USDA"** heading; **tap one** and its calories, saturated fat, sugar and protein are filled in for a default serving, with the **SmartPoints already calculated** for you.

- **Amount, units & servings — on every add path.** Tapping a food **or** the **＋** button opens the same add screen: an **amount** field with a **unit selector — grams, ounces, tablespoons, teaspoons, or cups** — plus a **servings** multiplier, so the macros (and the points) recompute live for a real portion (points = amount × servings). The default serving weight comes from USDA; change it for what you actually ate.
- **Still an estimate.** USDA is a nutrition reference, not WW's own database, so treat the numbers as a close approximation and confirm exact values in the WW app.
- **Manual fallback.** If a food isn't in the database, tap **＋** and enter its calories / sat fat / sugar / protein by hand, or use **"Known points"** to type a SmartPoints value directly. You can also save any food as a custom favorite.

The database is loaded from `foods.js` (a static script), so it works straight from `file://` — no network, no server.

---

## Recipes

Build a dish from its **ingredients** and let the app do the math. Open **Foods → + New recipe** and add each ingredient with an **amount** and a **unit** (grams, ounces, tablespoons, teaspoons, cups). As you finish typing a name it **auto-fills the points** — from a saved custom food or the USDA database (a green **USDA** / **auto** badge marks a matched ingredient); type the points by hand for anything that doesn't match, and the badge reads **manual**. Set the **servings** and the preview shows the **total** and the **per-serving** points.

- **Save & reuse.** A saved recipe shows up in the Foods list with its per-serving points and a **＋** button to **log one serving in one tap**. Tap the recipe's row to reopen and edit it.
- **Find them fast.** A **📖 Recipes** tab in the Foods section lists **every** recipe you've built (the search box filters them too). A **★** star on each row marks a **favorite**; favorites float to the top of every recipe list and also appear on the **★ Favorites** tab, in their own "Favorite recipes" group.
- **Log while saving.** Tick **"Log one serving now"** and the recipe is logged to the day you're on as it saves.
- **Still an estimate.** Matched ingredients pull from the same USDA / custom data, so treat the numbers as a close approximation and confirm exact values in the WW app.

---

## History, exercise & weight

- **History tab** — a bar graph of your **food totals vs. target**, plus a dated list (period range, food used, target, exercise earned, remaining). **Set the range** from the control at the top — **days, weeks, months, or years**, as many periods as you like — and the same range control drives the **weight** chart on the Weight tab.
- **Day navigation (Today tab)** — a bar above the log lets you step **back** or **forward** through days or **jump to today**, so you can log a late entry or review a past day without losing today's data.
- **Activity** — on the Today screen you **log exercise** (activity, minutes, intensity). The points it earns are added to **the day it was logged** (shown on the day's points); the weekly bar tracks the weekly pool (35 + daily roll-overs) and what overages have drawn from it.
- **Weight tab** — a **check-in** (date + weight in lb/kg) with a **line graph** of your weight over time and a dated list showing the change (Δ) from your last check-in. The tab also has three tools:
  - **Goal weight** — set a target (kg or lb) with an optional target date. A **progress bar** fills from your first check-in to the goal, shows how much is left ("X to gain/lose") and, with a date, the **weekly pace** needed to hit it. The goal also draws as a dashed line on the trend chart.
  - **BMI** — computes Body Mass Index (category + a colored scale marker). Pick the weight source: **your profile** or your **last check-in**. Categories: Underweight < 18.5, Normal 18.5–24.9, Overweight 25–29.9, Obese ≥ 30.
  - **Ideal weight** — six standard formulas (Devine ★, Robinson, Miller, Hamwi, Broca, Lorentz) for your sex and height, each shown in kg and lb. Devine is the most validated.
- **Week start day** — set in the *You* tab; the weekly window, the 7-day mini-chart, and the history weeks all follow it.

---

## Data & memory

Everything (profile, target, food log, custom foods, **recipes**, exercise, weight, goal, settings) is **your data**. It is **auto-saved on this device** the moment you change it:

- **Your device's browser store (`localStorage`)** is the primary copy — every edit is written the instant you make it, so a closed tab or an app you reopen always comes back to where you left off. The **"Last saved"** line shows when that happened.
- **`ww-logger.json`** in this folder is the **portable copy**. *Save to folder* writes your current data into it (on Safari/iPhone it downloads the file — drop it back into the folder; on Chrome/Edge it writes into the folder directly), and *Load from folder* / *Import* reads it back. That file is what travels when you copy the folder to a new device.
- **Weekly backup** — a reminder near the top nudges you to back up, and the **Data** card turns auto-reminders on/off and picks the interval (default every **7** days). A backup **writes a copy of all your data to a folder**, so a cleared phone or a new device loses nothing.

**Why auto-save to the device matters for the iPhone home screen:** an installed web app keeps its `localStorage` per origin, so your data survives closing and reopening the app. Keep a *Save to folder* copy too, because iOS can clear data for an app it hasn't opened in a long time.

Nothing is ever sent anywhere. 100% on-device.

---

## Disclaimer

SmartPoints is a **legacy** WW system (WW now uses "Points"). This app is an **estimate**, not affiliated with or endorsed by WW International, and is **not medical advice**. The exercise formula is a simplified activity-points model, not WW's official banked-points cap. The **BMI** and **ideal-weight** tools use standard reference formulas and are general estimates only, not a clinical assessment. Consult a healthcare professional before major dietary changes.
