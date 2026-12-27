# ABES Attendance & Timetable App

Standalone Android companion app (and bundled mobile-first UI) for ABES Engineering College students—kept completely separate from the [`abes-timetable`](https://github.com/Dev-Kartik-Codes/abes-timetable) website repository.

## Features
- **3-tab Android app (`Timetable` | `Attendance` | `ERP Sync`):**
  - **Timetable:** Clean section & lab-group (`All` / `G1` / `G2`) schedule viewer with live `Now` / `Up Next` status.
  - **Attendance:** Circular ring showing the portal / after-exemption `%`, balanced 2×2 summary grid (`Present / Total`, `Absent`, `Actual one`, `Exemption`), target `%` calculator (65%–90%), sorting/search/filters, quick `+P`/`+A` check-in linked to today's classes, and day-by-day `[+]` attendance log modal.
  - **ERP Sync (post-login auto-sync):** Opens the official `https://erp.abes.ac.in` portal inside an isolated WebView where the student completes their own login, OTP, and any reCAPTCHA directly. Once authenticated, the app automatically opens **My Attendance → View Attendance**, waits for the table to load, saves it locally (`#autosync=`), and switches straight back to the **Attendance** dashboard.
- **On-demand `[+]` day logs:** Open any subject's `[+]` modal on **ERP Sync** and tap **Import Visible Attendance / [+] Log** to save its date-wise `P`/`A` history.
- **Zero remote backend:** All attendance data is stored strictly on the student's device in app-private `localStorage`.

## Download the APK (No Android Studio Needed)
1. Open the **Actions** tab in this repository.
2. Select the latest green **Build Android Companion APK** run.
3. Scroll to **Artifacts** → download **`abes-timetable-debug-apk`** *(use Chrome on Android → **Desktop site** if the Artifacts section is hidden on mobile)*.
4. Extract the `.zip` and install **`app-debug.apk`**.

## Security & Privacy
- **Zero `@JavascriptInterface`** exposed to the remote ERP WebView.
- **Zero credential/OTP/cookie collection:** the extractor (`lib/erp-dom-extractor.js`) reads only visible attendance table rows, semester label, section text, and overall `Attendance %`.
- **Strict HTTPS & SSL error rejection:** `usesCleartextTraffic="false"`, `allowBackup="false"`, and `handler.cancel()` on SSL errors.
- Always get written college/IT approval before distributing any APK that embeds the official college ERP portal.

## Local Development & Tests
Requires Node.js 20+ (zero `npm install` needed):

```bash
npm test                 # Run all 22 unit tests
npm run sync:android     # Sync web assets & generate WebView scripts inside android-app/
```

To build locally in Android Studio, run `npm run sync:android`, open `android-app/`, sync Gradle, and build/run on an emulator or phone.

## Future Direct API Option
See [`docs/ERP_API_CONTRACT.md`](docs/ERP_API_CONTRACT.md) and [`docs/MANAGEMENT_PROPOSAL.md`](docs/MANAGEMENT_PROPOSAL.md) for the minimal read-only JSON API specification if the college ERP team later exposes an official endpoint.
