# YumTummy Flutter Mobile App — Beginner Build Guide (Android & iOS)

> **Important honest note:** This AI Studio environment runs on a web/Node.js server that does **not** have Flutter, Dart, Java, Android SDK, or Xcode installed. That means an installable `.apk`, `.aab`, or `.ipa` binary **cannot** be compiled inside this web editor.
>
> Everything inside `/flutter_app/` is a complete, real Flutter/Dart source project (Material 3, NOT a WebView wrapper) connected to the same Firebase project (`gen-lang-client-0691089184`) and Firestore database (`ai-studio-304b718b-5b72-4372-9aa5-832681538ba4`) as your live web app.

---

## Step 1: One-Time Firebase Setup (5 minutes)

1. Open your Firebase Authentication Providers page:
   `https://console.firebase.google.com/project/gen-lang-client-0691089184/authentication/providers`
2. Click **Email/Password**, toggle **Enable**, and click **Save**.
3. Open your live **Web Admin Panel** once and register your Super Admin email & password (or verify it is already claimed).

---

## Step 2: Option A — Free Cloud Android APK Build (No Coding Laptop Needed)

1. Download/export this project to your computer and push the contents of `/flutter_app/` to a **GitHub repository**.
2. In your GitHub repo, go to the **Actions** tab.
3. Click **Build YumTummy Android APK & AAB** → **Run workflow**.
4. Wait ~4–6 minutes for GitHub's cloud computer to compile the app.
5. Download `yumtummy-debug-apk` from the **Artifacts** section, unzip it, copy `app-debug.apk` to your Android phone, and install it.

> Note: Before publishing to real customers, add your Firebase `google-services.json` (see Step 3) so Android connects directly to your live Firebase database.

---

## Step 3: Option B — Build Locally on Windows, Mac, or Linux

1. Install **Flutter SDK** (stable 3.27.x recommended) from `https://docs.flutter.dev/get-started/install`.
2. Open a terminal inside the `flutter_app` folder and run:

```bash
flutter create . --platforms=android,ios --org in.yumtummy --project-name yumtummy_app
flutter pub get
```

3. Connect native Android & iOS to your live YumTummy Firebase project:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --project=gen-lang-client-0691089184
```

This replaces the placeholder Android/iOS App IDs in `lib/firebase_options.dart` and creates `android/app/google-services.json` and `ios/Runner/GoogleService-Info.plist`.

**Important:** Make sure `kFirestoreDatabaseId` stays set to:
```dart
'ai-studio-304b718b-5b72-4372-9aa5-832681538ba4'
```

4. Run a quick safety check and build your Android files:

```bash
flutter analyze
flutter build apk --debug
# For Google Play Store upload (after creating a release keystore):
flutter build appbundle --release
```

---

## Step 4: iOS / iPhone App Store Requirements

Apple requires **macOS + Xcode** to compile iOS apps:

1. Use a Mac computer (or a cloud Mac service like Codemagic / MacStadium).
2. Install **Xcode** from the Mac App Store and sign up for an **Apple Developer Program** account ($99/year).
3. Inside `flutter_app`, run:

```bash
flutter pub get
cd ios && pod install && cd ..
open ios/Runner.xcworkspace
```

4. In Xcode, select your Apple Developer Team under **Signing & Capabilities**, then run **Product → Archive** to upload to **TestFlight / App Store**.

---

## What Is Still Inactive Until External Services Are Connected

- **Online card / Razorpay payments:** Disabled by default. Requires Razorpay merchant KYC, API keys stored on a secure backend, and webhook verification. Cash on Delivery (COD) and manual UPI instructions work immediately.
- **Push notifications (FCM):** Package installed; requires Firebase Cloud Messaging setup and server-side trigger/Cloud Function (not yet deployed on Starter Tier).
- **Live moving GPS tracking:** Order tracker shows real 7-stage database updates (`Placed` through `Delivered`). Live rider map pins require Google Maps API billing and background location setup.
- **SMS / WhatsApp alerts:** Requires an external provider such as MSG91, Twilio, or WhatsApp Business API.
- **Final legal policies:** Draft policy summaries are inside the app; have a qualified lawyer review final Privacy Policy, Terms & Conditions, and Refund Policy before store submission.
