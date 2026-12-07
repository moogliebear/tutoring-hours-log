# Tutoring Hours Log

A single-page app for logging tutoring sessions and invoices by voice, with quarterly, half-year and annual hour totals per client and a one-click Excel export.

## Use it

Open `index.html` in Chrome or Edge, or visit the GitHub Pages link for this repository.

1. Tap the red mic and speak, e.g. *"Tutored Maya Patel for an hour and a half today at $60 an hour, then 45 minutes with Leo yesterday."* or *"Invoice 1042 to Leo Brooks for $240, paid."* You can also type.
2. Check the entries it reads out of your sentence, fix anything, and tap **Save to log**.
3. See **Client totals** for hours by quarter, half year and year.
4. **Download Excel workbook** for an `.xlsx` with Sessions, Invoices, Quarterly, Half-Year and Annual sheets (the summary sheets use live SUMIFS formulas).

## Where your data lives

When run from GitHub Pages or your own computer, entries are saved in that browser's local storage only: they don't sync between devices, and clearing browser data erases them. Download the Excel workbook regularly as a backup; **Import .xlsx** loads it back.

Voice input uses the browser's built-in speech recognition (Chrome, Edge, Safari). Quarters follow the calendar year.

## Publish on GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. The app appears at `https://<your-username>.github.io/<repo-name>/` after a minute or two.
