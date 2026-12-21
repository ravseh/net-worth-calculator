# Salary to Net Worth

An interactive calculator that projects savings and net worth year by year from monthly earnings, expenses and current savings, with conversions between Indian rupees, US dollars, British pounds and Bahraini dinars.

**Live page:** https://ravseh.github.io/net-worth-calculator/

## How it works

- The whole calculator is one file, `index.html` (plus the `fonts/` folder). There is nothing to install or build.
- Your inputs are saved only in your own browser (local storage). The numbers you type are never sent anywhere. Each page has a "Forget my numbers" button.
- If a visitor taps Accept on the cookie banner, Google Analytics counts visits and which buttons are used (never the amounts typed). See [privacy.html](privacy.html).
- Fonts are stored in `fonts/` (SIL Open Font License, see the `OFL-*.txt` files), so nothing loads from Google before consent.
- Exchange rates default to the European Central Bank reference rates for 7 Dec 2026 and the Central Bank of Bahrain dinar peg. You can type your own rates on the page.

## Updating the page

Replace `index.html` with the new version and commit it. GitHub Pages republishes the site automatically within a minute or two.

This is a simple model, not financial advice.

This page never asks for logins, bank details or money. To report a problem, see [SECURITY.md](SECURITY.md).
