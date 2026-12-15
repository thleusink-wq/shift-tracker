# Shift Tracker

## Purpose
Shows my real hourly pay after gas for my pizza delivery shifts. Live on GitHub Pages at
https://thleusink-wq.github.io/shift-tracker and installed on my iPhone's home screen.

## Files
- `index.html` — the whole app (HTML, CSS and JS in one file)
- `manifest.json` — home-screen app manifest
- `sw.js` — service worker (offline cache)
- `icon-180.png`, `icon-512.png` — app icons

## Flow
1. Enter the starting odometer and tap **Start shift**.
2. Tap **End shift** and enter the ending odometer, deliveries and tips.
3. Hours come from the timer.

## Pay
- Wage: $8.25/hr, same rate all shift.
- Mileage reimbursement is per mile ($0.55), auto-filled from miles driven.
- Car: Suburban at 13.4 MPG.
- Gas price is set in Settings.

## Data
- Saved only on my phone, in `localStorage`.
- **Never change the storage key** (`shiftTracker.v1`) or break existing saved shifts.
  Any change to the saved data shape must still load old data.
- Export to CSV is the backup; Import CSV (Settings) restores it, merging and skipping duplicates.
  Keep the export columns compatible with the importer.

## Style
Black and red, matching my portfolio site.

## Updates
After any change, bump the `CACHE` version in `sw.js` (e.g. `shift-tracker-v1` → `shift-tracker-v2`)
so the home-screen app picks up the new version, then commit and push.
