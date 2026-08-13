# Google Play Store Publishing Guide — Native App (Built with Code)

## Overview

This document outlines all steps to **directly publish** a **native Android app** (developed with Kotlin/Java) on the Google Play Store — production track only. It includes key points that trigger rejection and best practices tailored to code-based native apps.

---

## Prerequisites

1. **Google Play Developer Account** — Register at [play.google.com/console](https://play.google.com/console). One-time fee: $25 USD.
2. **Signed Android App Bundle (.aab)** — Built and ready for release.
3. **App signing key** — Use **Google Play App Signing** (recommended).
4. **App icon** — 512x512 px, 32-bit PNG, max 1 MB.
5. **Feature graphic** — 1024x500 px, max 1 MB.
6. **Screenshots** — Minimum 2 per phone, 2–8 per tablet.
7. **Privacy policy URL** — Required if collecting personal data.
8. **Content rating questionnaire** completed.
9. **Data Safety form** prepared.

---

## Step-by-Step Publishing Process (Direct Production Publish)

### Step 1: Prepare Your Native App for Release

- **Remove debug tools & logging**:
  ```kotlin
  // Remove: Log.d(), debug flags
  ```
- **Enable ProGuard / R8** in `build.gradle`:
  ```gradle
  buildTypes {
      release {
          minifyEnabled true
          shrinkResources true
          proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
      }
  }
  ```
- **Set version code and version name**:
  ```gradle
  defaultConfig {
      applicationId "com.yourapp"
      minSdkVersion 21
      targetSdkVersion 33
      versionCode 1
      versionName "1.0"
  }
  ```
- **Target API 33+** (required as of Aug 2024).
- **Remove test code, mock data, and dev-only features**.
- **Handle errors gracefully** — Show retry or fallback UI.
- **Test on real devices** — Multiple screen sizes and Android versions.
- **Build signed AAB**:
  ```bash
  ./gradlew bundleRelease
  ```

#### Security & Code Integrity
- **Native code (NDK)** — If using JNI/native libs, obfuscate with ndk { debugSymbolLevel 'none' }.
- **Certificate pinning** — Recommended for apps that communicate with sensitive APIs.
- **API communication** — Use HTTPS only, avoid hardcoded secrets in code or strings.

### Step 2: App Signing

- **Enroll in Google Play App Signing** — Google manages your key.
- **Never commit keystore or passwords** to version control.
- **Back up your keystore** offline.

### Step 3: Create a Play Console Listing (Production)

1. Sign in to [Google Play Console](https://play.google.com/console).
2. Go to **All apps** → **Create app**.
3. Select:
   - App name
   - Default language
   - App type: **Application**
   - Free or Paid
   - Devices: **Phone & Tablet** (add others only if supported)
4. Accept the **Developer Distribution Agreement**.

> No testing track used — direct to production.

### Step 4: Fill Store Listing

- **App name** — ≤ 30 characters. Must match `applicationLabel` in manifest.
- **Short description** — ≤ 80 characters. Summarize the core app purpose.
- **Full description** — ≤ 4,000 characters. Describe features, use cases, and target audience.
- **Screenshots** — Minimum 2 per major device type (phone/tablet). Show real UI, not placeholder/mock content.
- **Icon** — 512x512 px, 32-bit PNG.
- **Feature graphic** — 1024x500 px.
- **Category** — Choose from Play Store categories (e.g., Productivity, Tools, Health).
- **Promotional video** — Optional YouTube walkthrough (highly recommended).
- **Contact details** — Email (required).
- **Privacy policy** — Required if collecting personal data. Must be a working https URL.

### Step 5: Content Rating

1. Go to **Policy > App content > Content rating**.
2. Complete the questionnaire.
3. Be accurate about violent, mature, or sensitive content.

### Step 6: Pricing & Distribution

- Set pricing (Free or Paid).
- Select device types (typically Phone & Tablet).
- Select distribution:
  - ☑ **Public** (visible to everyone on Play Store).
- Select countries/regions — **All countries** unless restricted.

### Step 7: App Content (Policy & Declarations)

Fill out **Policy > App content**:

- **Sensitive permissions** — Justify each permission (e.g., CAMERA for QR scanning, LOCATION for maps).
- **Data safety form** — Declare:
  - Data types collected (e.g., email, location)
  - Whether data is linked to the user or shared with third parties
  - Data retention and deletion options
- **Target API level** — Must be 33+.
- **Ads declaration** — Yes/No.
- **Security practices** — Declare whether data is encrypted in transit.

### Step 8: Upload the App Bundle (.aab) — Production

1. Go to **Release > Production**.
2. Click **Create release**.
3. Enter:
   - **Release name** (e.g., `v1.0.0`)
   - **Release status**: **Production**
4. **Upload the `.aab`** file.
5. **Release notes** — Describe what is new in this release:
   - *Example: "Initial release. Core features include X, Y, Z."*
6. Click **Save**.

### Step 9: Review & Rollout to Production

1. Go to **Release > Production > Review**.
2. Confirm:
   - ✅ Store listing complete
   - ✅ Content rating done
   - ✅ Pricing & distribution set
   - ✅ App content declared
   - ✅ AAB uploaded
   - ✅ Privacy policy linked
3. Click **Review and rollout to production**.
4. Click **Rollout to production**.

---

## Review Timeline: After Publish

| Stage | Duration |
|:---|:---|
| Google review | ~1 hour to 3 business days (typically 1–2 days) |
| App live after approval | Within 24 hours |
| **Total to live** | **~1–5 days (normal)** |

> For launch-day scenarios, publish at least 5–7 business days in advance.

---

## Key Points That Can Cause Rejection (Native App)

| Rejection Cause | Reason |
|---|---|
| **Poor functionality** | App crashes, freezes, or has broken features. |
| **Misleading metadata** | App name/description/screenshots don’t match actual app. |
| **No real functionality** | Placeholder content, empty screens, or test data. |
| **Missing privacy policy** | If collecting personal or sensitive data. |
| **Unnecessary permissions** | Requesting SMS, contacts, etc., without justification. |
| **Performance issues** | Slow startup, ANR (Application Not Responding). |
| **Insecure data handling** | Sending data over HTTP or exposing secrets/keys. |
| **Impersonation** | Using another brand/trademark/logo without permission. |
| **Spam/MinFunctionality** | Low-quality or duplicated apps. |
| **Ads not labeled** | If app contains ads without declaring it. |

---

## Best Practices — Native App Development & Publishing

### App Development
- **Target latest Android** — Always compile against latest stable SDK.
- **Test on multiple devices** — Real hardware + Firebase Test Lab.
- **Minimize permissions** — Only request what you truly need.
- **Handle offline states** — Show fallback UI or cached data.
- **Optimize performance** — Fast startup, lazy loading, avoid jank.

### App Signing & Security
- **Use Google Play App Signing**.
- **Keep your keystore secure** — Back it up offline.
- **Enable ProGuard/R8** — Avoid reverse engineering.
- **Never hardcode secrets** — Use secure backend APIs.
- **Use HTTPS + TLS 1.2+** — All network traffic encrypted.

### Store Listing (ASO — App Store Optimization)
- **Keyword-rich description** — Target relevant, high-volume search terms.
- **High-quality screenshots** — Show real screens, highlight core features.
- **Promotional video** — Demonstrates app’s value in first few seconds.
- **Clean, branded icon & graphic** — Professional visual identity.

### Accessibility & Internationalization
- **Accessibility** — Content descriptions, focus navigation, screen reader support.
- **Localization** — Translate strings and store assets for key markets.
- **RTL support** — For languages like Arabic, Hebrew.

### Updates & Maintenance
- **Use staged rollouts** (10–100%) for production updates.
- **Monitor with Crashlytics** — Fix crashes fast.
- **Changelog clarity** — Highlight new features, bug fixes, performance improvements.
- **Respond to reviews** — Address negative feedback promptly.

### Legal & Compliance
- **Comply with Developer Policy** — [Policy link](https://play.google.com/about/developer-content-policy/)
- **Accurate Data Safety form** — Must match your app’s actual data behavior.
- **GDPR / CCPA** — If serving EU/CA users, ensure legal compliance.
- **Export compliance** — Follow relevant U.S. export regulations.

---

## Common Publishing Commands

```bash
# Build release AAB
./gradlew bundleRelease

# Sign APK (if using APK instead of AAB)
zipalign -v -p 4 app-release-unsigned.apk app-release-aligned.apk
apksigner sign --ks my-release-key.jks --out app-release-final.apk app-release-aligned.apk
apksigner verify --print-csigs app-release-final.apk
```

---

## Summary Checklist — Direct Production Publish (Native)

| Task | Done |
|---|---|
| Register Google Play Developer Account | ☐ |
| Build signed AAB with ProGuard enabled | ☐ |
| Enroll in Google Play App Signing | ☐ |
| Remove debug tools & test/mock data | ☐ |
| Target API 33+ in build.gradle | ☐ |
| App name matches store listing | ☐ |
| Fill store listing (description, icon, screenshots) | ☐ |
| Upload screenshots for phone & tablet | ☐ |
| Select correct category | ☐ |
| Complete content rating questionnaire | ☐ |
| Set pricing & public distribution | ☐ |
| Declare/justify all requested permissions | ☐ |
| Complete Data Safety form accurately | ☐ |
| Provide privacy policy URL | ☐ |
| Upload AAB to Production track | ☐ |
| Enter release notes | ☐ |
| Review and roll out to production | ☐ |
| Wait 1–5 business days for approval | ☐ |
| Monitor post-launch (crashes, reviews, installs) | ☐ |