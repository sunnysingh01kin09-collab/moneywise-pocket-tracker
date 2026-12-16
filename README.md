# MoneyWise: Pocket Money and Savings Tracker

A browser-based tracker that helps students see where their pocket money goes and how much to save to reach a goal. Built for the IAIB 2026 screening round. No login, no server. Use sample or fictional data only.

## Features
1. Add entries with validation (blank, negative, invalid or future dates)
2. Saved history, newest first, kept in the browser with localStorage
3. Edit and delete, with instant updates
4. Search, category filter and date range
5. Savings goal, totals, category chart and progress bar
6. Smart alerts: daily saving needed, top category share, spending this week, inactivity

Extras: frosted glass design, swipe to edit or delete, motion that follows touch, monthly budget, no-spend streak, milestone badges, sample data.

## How calculations work
- Saved towards the goal = current balance (never below 0)
- Daily amount = (target − saved) ÷ days until the target date, rounded up
- "This week" = today and the previous 6 days

## Run
Open `index.html` in any modern browser.

## Screenshots
Add `laptop.png` and `phone.png` to a `screenshots` folder, then link them here.

## Tools and libraries used
- Claude (Anthropic): AI assistance in writing the code and README
- HTML, CSS, vanilla JavaScript (no libraries)
- Google Fonts: Baloo 2, Mukta
