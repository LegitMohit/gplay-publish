# Google Play Store Publishing Guide — General Publication

## Overview

This is a **general-purpose** guide for publishing any Android app on the Google Play Store. Use this as a baseline for all apps — whether native, hybrid, or web-based — being published directly to the production track (no testing tracks needed).

---

## Prerequisites

1. **Google Play Developer Account** — Register at [play.google.com/console](https://play.google.com/console). One-time fee: $25 USD.
2. **Signed Android App Bundle (.aab)** — Generated from Android Studio or CLI.
3. **App signing key** — Prefer **Google Play App Signing** (recommended).
4. **App icon** — 512x512 px, 32-bit PNG, max 1 MB.
5. **Feature graphic** — 1024x500 px, max 1 MB.
6. **Screenshots** — 2–8 per device type (Phone, Tablet).
7. **Privacy policy URL** — https URL required if collecting personal data.
8. **Content rating questionnaire** completed.
9. **Data Safety form** prepared — Accurate and up-to-date.
10. **App description & short synopsis** ready.

---

## Step-by-Step Publishing Process (Direct Production Publish)

### Step 1: Build & Prepare the Release

- **Build a signed AAB**:
  ```bash
  ./gradlew bundleRelease
  ```
- **Enable R8/ProGuard** for code shrinking & obfuscation.
- **Set versionCode + versionName** — versionCode must increment on every update.
- **Target API 33+** (required by Google Play).
- **Test on real devices** — Ensure stability, performance, and responsiveness.
- **Remove debug tools, logs, dev-flavor code**.

### Step 2: App Signing

- **Enroll in Google Play App Signing** (recommended):
  - Let Google manage your production signing key.
  - You upload unsigned apps or use an upload key.
- **Back up keystore** offline (if managing your own).
- **Never commit keystore/passwords** to version control.

### Step 3: Create App Listing in Play Console

1. Go to [Google Play Console](https://play.google.com/console).
2. **All apps** → **Create app**.
3. Provide:
   - App name
   - Default language
   - App type (Application or Game)
   - Pricing tier (Free / Paid)
   - Device types (Phone & Tablet, etc.)
4. Accept the **Developer Distribution Agreement**.

> Direct production release — no internal/closed/open testing tracks used.

### Step 4: Store Listing

- **App name** — ≤ 30 characters, visible on device and store.
- **Short description** — ≤ 80 characters summarizing the app’s purpose.
- **Full description** — ≤ 4000 characters describing features, functionality, and value.
- **Graphics**:
  - Upload screenshots — minimum 2 per device type.
  - Upload icon (512x512 PNG).
  - Upload feature graphic (1024x500 PNG/JPG).
- **Category** — e.g., Productivity, Tools, Entertainment, Education.
- **Promotional video** — Optional; YouTube link (recommended).
- **Contact details** — Email (required).
- **Privacy policy URL** — Required if collecting personal data.

### Step 5: Content Rating

1. Go to **Policy > App content > Content rating**.
2. Complete the questionnaire.
3. Rate all applicable content types honestly.

### Step 6: Pricing & Distribution

- Set pricing (Free / Paid).
- Select target devices.
- Select **Public** distribution (visible on store).
- Choose countries/regions for availability.

### Step 7: App Content (Policy & Compliance)

Complete **Policy > App content**:

- **Sensitive permissions** — Declare all permissions used. Justify sensitive ones.
- **Data safety** — Complete the Data Safety form detailing:
  - What data you collect
  - Whether it’s linked to identity
  - Whether it’s shared with third parties
- **Target API level** — Minimum API 33 (Android 13+).
- **Ads** — Declare if the app contains ads.
- **Security practices** — Declare data encryption in transit.

### Step 8: Upload Release to Production

1. Go to **Release > Production**.
2. Click **Create release**.
3. Enter:
   - Release name (e.g., `v1.0`)
   - Release status: **Production**
4. Drag-and-drop or browse to upload the `.aab`.
5. Add **Release notes** (max 500 chars).
6. Save.

### Step 9: Review & Roll Out

1. Navigate to **Review** tab under Production.
2. Check everything is complete:
   - ✅ Store listing
   - ✅ Content rating
   - ✅ Pricing & distribution
   - ✅ App content (permissions, data safety, etc.)
   - ✅ AAB uploaded
   - ✅ Privacy policy linked
3. Click **Review and rollout** → **Rollout to production**.

---

## Review Timeline: After Publish

| Stage | Duration |
|:--|:--|
| Google review | ~1 hour to 3 business days (~1–2 days is typical) |
| App goes live after approval | Within 24 hours |
| **Total time to live** | **~1–5 days total** |

> To avoid missing launch dates, submit at least **5–7 business days** before planned go-live.

---

## Key Points That Can Cause Rejection

| Cause | Reason |
|---|---|
| **Crashes or errors** | App fails to launch or crashes during basic use. |
| **Misleading store assets** | Title/description/screenshots don’t reflect real app. |
| **No privacy policy** | If collecting personal/sensitive data without one. |
| **Hidden/invasive behavior** | Unexpected redirects, malware-like behavior. |
| **Spam or minimum functionality** | App provides little/no real utility or duplicates others. |
| **Unnecessary permissions** | Requesting SMS, contacts, call logs without reason. |
| **Insecure communication** | HTTP traffic, unencrypted data transfer. |
| **Trademark violation** | Unauthorized use of logos, names, or brand assets. |
| **Incorrect Data Safety form** | Mismatch between declared and actual data use. |
| **Missing required assets** | No screenshots, feature image, or icon. |
| **Impersonation** | Pretending to be another well-known app or developer. |

---

## Good Practices — Any App

### Development & Build
- **Target latest Android API** — Always build against latest stable SDK.
- **Minimum viable functionality** — App must deliver real value beyond a link or placeholder.
- **Performance optimized** — Fast load times, smooth transitions, minimal memory usage.
- **Offline resilience** — Show proper error/retry when network unavailable.
- **Logging removed** — No verbose logs in release.

### Signing & Security
- **Google Play App Signing** — Use it.
- **Obfuscation** — Enable ProGuard/R8.
- **No hardcoded secrets** — API keys, tokens, passwords must be backend-managed.
- **Secure network configs** — Enforce HTTPS.

### Store Assets & Metadata
- **Relevant keywords** — Include high-traffic terms naturally in description/title.
- **Clear screenshots** — Show real app usage, not fake/mockups.
- **Engaging video** — Showcase top user journeys in 30–60 sec.
- **Professional visuals** — High-res, branded icon and feature image.

### Accessibility & Localization
- **Screen reader support** — Add content descriptions, logical focus order.
- **Large text support** — Respect system font scaling.
- **Localization** — Translate assets and strings for top markets.
- **RTL layout support** — For bidirectional language support.

### Updates & Monitoring
- **Staged rollouts** — Gradually increase % of users (e.g., 10%, 50%, 100%).
- **Firebase Crashlytics** — Detect and fix crashes immediately.
- **Clear changelogs** — List new features, bug fixes, improvements.
- **Proactive review responses** — Reply to user feedback professionally.

### Compliance & Policies
- **Read Google Play policies** — Avoid spam, impersonation, restricted content.
- **Accurate Data Safety form** — Must match actual app behavior.
- **GDPR/CCPA** — Comply with privacy laws if serving EU/CA users.
- **Export compliance** — Ensure adherence to U.S. export regulations.

---

## Useful Commands

```bash
# Build signed AAB
./gradlew bundleRelease

# (Optional) APK build, zipalign, sign
./gradlew assembleRelease
zipalign -v -p 4 app-release-unaligned.apk app-release-aligned.apk
apksigner sign --ks keystore.jks --out app-release.apk app-release-aligned.apk
apksigner verify app-release.apk
```

---

## Summary Checklist — General Publication

| Task | Done |
|---|---|
| Google Play Developer account registered | ☐ |
| Signed AAB built (with ProGuard/R8) | ☐ |
| Target API 33+ | ☐ |
| versionCode incremented | ☐ |
| App signing enrolled or keystore secured | ☐ |
| App name ≤ 30 chars and consistent | ☐ |
| Store listing filled (title, description, keywords) | ☐ |
| Screenshots (phone + tablet) uploaded | ☐ |
| Icon (512×512) + feature graphic (1024×500) uploaded | ☐ |
| Category selected appropriately | ☐ |
| Content rating completed | ☐ |
| Pricing & public distribution set | ☐ |
| Permissions justified & declared | ☐ |
| Data Safety form completed accurately | ☐ |
| Privacy policy provided (if data collected) | ☐ |
| AAB uploaded to Production track | ☐ |
| Release notes written | ☐ |
| Review completed → Rollout initiated | ☐ |
| Google review waited (1–5 business days) | ☐ |
| Post-launch monitoring started (crashes, ratings) | ☐ |