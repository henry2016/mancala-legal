# Privacy Policy for Henry's Mancala

**Effective Date:** December 7, 2026

Henry's Mancala is an offline-first board game. **We never collect personal information** (such as your name, email address, account ID, device identifiers, precise location, or IP address), and we do not use third-party advertising or tracking SDKs.

## 1. Optional Anonymous Usage Statistics (Off by Default)
- **Opt-in only:** Anonymous usage statistics (**"Help improve the game"**) are **off by default**. Nothing is recorded or sent unless you explicitly opt in during first-run setup or in **Settings → System & Info → Privacy**.
- **What is sent if you opt in:**
  - Unlinked gameplay counts and rough bucketed ranges (for example, games started/completed, win/loss/draw counts by AI difficulty, hints/undos used, install-age bucket, and coarse play-time range).
  - App settings and effective app language (never your OS region string or player display names).
  - Optional in-app feedback rating (1–5) and preset reason tags if you choose to submit feedback.
  - **Approximate country:** When a report arrives, our Cloudflare Worker records only the coarse 2-letter country code derived transiently at the network edge without reading, logging, or storing your IP address.
- **What is never collected or sent:** No names, email addresses, IP addresses, advertising IDs, device fingerprints, install IDs, or cross-report user IDs. Reports cannot be linked to you or to each other.
- **Retention & control:**
  - You can turn usage statistics off at any time in **Settings → System & Info → Privacy**, which immediately stops collection and wipes all local counters and unsent reports on your device.
  - You can inspect the exact next report before it is sent via **Show the next report** in Privacy settings.
  - Unsent local reports expire after 30 days; raw aggregate reports stored on our Cloudflare D1 database are automatically deleted after 14 months.

## 2. In-App Purchases
- Mancala offers an optional one-time in-app purchase (**Master Opponents**) to unlock higher-difficulty AI opponents.
- All purchase, payment, and license-verification transactions are handled directly by your platform app store (such as the **Microsoft Store** on Windows or **Google Play** on Android).
- **We never see, collect, or store your payment information, billing details, or store account credentials.**
- The app queries the store's built-in platform API solely to check or restore your purchase entitlement and caches a local unlock flag on your device.
- Any information processed by your app store to complete or verify a purchase is governed by that store's own Privacy Policy.

## 3. Local Storage on Your Device
- Your game preferences (such as selected AI difficulty, board theme, audio volume, language, and optional local player display names), saved games, cached purchase-unlock status, consent choice, and (if opted in) local usage counters are stored **exclusively on your own device** (`SharedPreferences` on Android/iOS/Desktop, or browser `localStorage` on Web).
- Player display names and saved games never leave your device. You can delete all local app data at any time by clearing the app's storage or uninstalling the app.

## 4. Device Features Used Locally
- **Audio & Text-to-Speech:** Bundled sound effects and music are played locally. Optional voice announcements use your device's built-in Text-to-Speech engine.
- **Platform Detection:** The app checks local device capabilities (for example, whether it is running on a TV vs. a phone) solely in memory to adapt D-pad/touch controls.

## 5. Children's Privacy
Because Mancala does not collect, store, or transmit personal information from any user, it does not knowingly collect personal information from children under 13 (or the applicable age in your jurisdiction).

## 6. Changes to This Policy
If future updates introduce any new data-handling features, this Privacy Policy will be updated before those changes take effect.

## 7. Contact
If you have questions about this Privacy Policy, please contact the developer at:
- **Email:** `mancalasupport@duck.com`
- **Developer:** Henry (`henry2016`)
