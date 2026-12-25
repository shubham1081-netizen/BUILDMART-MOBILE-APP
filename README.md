# BUILDMART Android Edition 2.1.0 — development source project

This project now contains a redesigned mobile shopping storefront layered onto the existing BUILDMART catalogue and order workflows. It is a development build, not a production-certified release.

## Work completed in this iteration
- Reworked the mobile storefront presentation: dark branded search header, Jaipur launch hero, clear catalogue entry points, category tiles, project-stage shortcuts and popular product cards.
- Popular product cards use the existing catalogue records and existing product-image renderer; Add to cart and View details call the app's existing cart and product-detail functions.
- Added 30 catalogue candidates across cement, steel, AAC blocks, tiles, paints, waterproofing, plumbing, faucets, sanitaryware, electrical, boards and modular-kitchen fittings.
- New catalogue prices are explicitly indicative. These 30 new records are quote-only: they cannot be added to the checkout cart until supplier rates, taxes, pack sizes and availability are verified and the catalogue is deliberately published.
- Hardened catalogue initialization to discard an empty catalogue slot and re-index product IDs consistently.
- Kept existing cart, product detail, compare, wishlist, login, supplier, admin, bulk-order and delivery workflows in place.

## Android project
- Native Android WebView host with progress feedback and load-error state.
- DOM storage, file chooser and geolocation permission handling.
- Mixed-content loading disabled; selected WhatsApp/Maps/Play links are handed to Android.
- Back navigation and exit confirmation.

## Build instructions
1. Open this folder in Android Studio (Hedgehog or newer).
2. Install Android SDK Platform 35 and JDK 17 if prompted.
3. Allow Gradle to download Gradle 8.7 and Android Gradle Plugin 8.6.1.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK should be generated under `app/build/outputs/apk/debug/`.

## Not yet completed / release blockers
- No installable APK has been compiled or signed in this environment: Android SDK, Gradle and Android build tools are not installed here.
- The original Android Java/Kotlin source was not included in the supplied APK; this is a reconstructed Android host around the shared app interface.
- The new SKUs do not yet have verified, SKU-matched product photographs. Existing catalogue imagery/illustrations are retained. Do not treat generic illustrations as manufacturer product photography.
- New SKU prices are placeholders for catalogue development and must be replaced with supplier-confirmed Jaipur prices before customer sale.
- The PHP API is not connected to a deployed production domain. Authentication provider, payment gateway credentials, GST/e-way bill integrations and live delivery partner feeds remain to be configured and tested.
- The PHP backend requires a security remediation and authorization review before public launch.
- No end-to-end tests with real customer, supplier, transporter or admin accounts have been run.

## Release rule
Do not publish this development build to the Play Store or use the indicative catalogue rates for customer billing until the above blockers are closed and a signed APK has passed device testing.

## Cloud debug APK build (GitHub Actions)
The repository includes `.github/workflows/android-debug-apk.yml`.

1. Upload/push this project to a GitHub repository, preserving the `.github/workflows/` directory.
2. In GitHub, open **Actions → BUILDMART Android Debug APK**.
3. Select **Run workflow** (or push a change to `main`/`master`).
4. Wait for the `Build and publish debug APK` job to finish successfully.
5. Open the completed workflow run and download the **BUILDMART-2.1.0-debug-APK** artifact. Extract the ZIP to obtain `app-debug.apk` and its SHA-256 checksum.
6. Transfer `app-debug.apk` to the Android phone and install it. If Android blocks installation, allow installation from that file manager/browser for this test build.

The workflow uses JDK 17, Gradle 8.7, Android SDK Platform 35 and Build Tools 35.0.0. It creates a **debug APK**, not a Play Store release. The workflow does not require signing secrets or production credentials.
