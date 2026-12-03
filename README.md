# WorkCalc – Android-ready PWA

WorkCalc is a bilingual (Croatian/English) shift and earnings tracker.

## Features
- Add shifts with date, start/end time, hourly rate, extra percentage and unpaid break.
- Automatically calculates paid hours and earnings.
- Monthly dashboard and shift history.
- CSV export and print-to-PDF.
- Local device storage; no account or server required.
- Installable as an app from a supported Android browser and works offline after first load.

## Run locally
Serve this folder over HTTPS or localhost (service workers require a secure context). For example:
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Install on Android
1. Upload the folder contents to an HTTPS host (for example GitHub Pages or another static host).
2. Open the website in Chrome on Android.
3. Use the browser menu → **Install app** / **Add to Home screen**.

## Google Play
This project is a PWA, not yet a signed Android APK/AAB. To publish on Google Play, wrap it with a trusted Android PWA/TWA workflow (such as Bubblewrap), configure the package ID and signing key, test it, and upload the AAB through a developer account. Google Play developer registration and current age/account requirements apply.

## Important limitations
- All data stays in the browser on the device. Clearing browser data may erase it; export CSV backups.
- Sunday/holiday premiums are entered manually using the Extra (%) field. The app does not automatically know country-specific holiday rules.
- Earnings are gross estimates based on the hourly rate entered; taxes and payroll rules are not calculated.
