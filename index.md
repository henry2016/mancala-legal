# Privacy Policy for Mancala

**Effective Date:** December 5, 2026

Mancala is an offline-first board game. **The developer does not collect your name, email address, account details, device identifiers, or any information that identifies you.** Except for optional in-app purchase checks handled by your app store and optional anonymous usage statistics (which are **off by default**), the app makes no network requests.

## 1. Data Collection and Sharing
- **No personal information** (such as your name, email address, precise location, or user/device/advertising identifiers) is collected, stored, or shared by the developer.
- **No advertising or third-party tracking SDKs** are used, and no data is ever sold.
- **No developer user accounts** are required to play.

## 2. Optional Anonymous Usage Statistics (Opt-In Only)
During initial setup or in **Settings**, you may choose to turn on **Help improve the game**. It is **off by default**, and nothing is recorded or sent unless you explicitly turn it on.

If you opt in, the app periodically sends standalone, unlinked reports (at usage milestones and when an in-app purchase is made) containing only:
- **Gameplay & feature counts:** games started, completed, and won/lost/drawn by opponent tier; hints, undos, and Pie swaps used; and which settings/features have been used.
- **Coarse relative ranges (never exact dates or times):** rough ranges for how long ago the app was installed, active days, play time, and games played before purchasing.
- **App context:** app version, platform (such as Windows or Android), form factor (such as phone, TV, or desktop), current app language (and whether it uses the system default), and whether Master Opponents is unlocked.

**What is never sent:** player names, saved-game names, store account details, purchase receipts, exact timestamps, time zone, device model, OS build number, board positions, IP addresses, or any persistent or random identifier. Reports cannot be linked to one another or to any person.

**How reports are processed and kept:**
- Reports are sent over encrypted **HTTPS** to **Cloudflare** (Cloudflare Workers/D1), acting as a service provider. Cloudflare processes your IP address transiently in transit to deliver the network request, and the service is configured **not** to read, log, or store IP addresses.
- Stored aggregate reports are deleted after **14 months**.
- **Your control:** You can view the next report before it is sent, or turn statistics **off** at any time in **Settings**. Turning it off immediately stops collection and deletes all unsent statistics stored on your device.

## 3. In-App Purchases (Handled by App Stores)
- Mancala offers an optional one-time in-app purchase (**Master Opponents**) to unlock higher-difficulty AI opponents.
- All purchase, payment, receipt, and license-verification transactions are processed directly by your platform's app store (such as the **Microsoft Store** on Windows, **Google Play** on Android, or the **Apple App Store** on iOS/macOS).
- **The developer never sees, collects, or stores your payment information, billing details, or store account credentials.**
- To check or restore whether you own Master Opponents, the app queries your platform's official store API (for example, `Windows.Services.Store.StoreContext` on Windows) and caches only your local unlock status on your device.
- Any data processed by an app store to complete or verify a purchase is governed by that store provider's own privacy policy (for example, Microsoft's Privacy Statement or Google's Privacy Policy).

## 4. Local Storage on Your Device
- Your game preferences (such as selected AI difficulty, board theme, audio volume, language, and optional player display names), saved games, first-launch date (used locally only to compute coarse age ranges), consent choice, and cached purchase-unlock status are stored **exclusively on your own device** (`SharedPreferences` on Android/iOS/Desktop, or browser `localStorage` on Web).
- This local data can be deleted at any time by clearing the app's storage or uninstalling the app.

## 5. Device Features Used Locally
- **Audio & Text-to-Speech:** Bundled sound effects and music are played locally. Optional voice announcements use your device's built-in Text-to-Speech engine.
- **Platform Detection:** The app checks local device capabilities (for example, whether it is running on a TV vs. a phone) solely in memory to adapt D-pad/touch controls.

## 6. Children's Privacy
Mancala does not knowingly collect personal information from children under 13 (or the applicable age in your jurisdiction). Optional usage statistics are off by default, collect no personal information, persistent identifiers, or IP addresses, and can be disabled at any time.

## 7. Changes to This Policy
If future updates change how data is handled, this Privacy Policy will be updated before those changes take effect.

## 8. Contact
If you have questions about this Privacy Policy, please contact the developer at:
- **Email:** `mancalasupport@duck.com`
- **Developer:** Henry (`henry2016`)
