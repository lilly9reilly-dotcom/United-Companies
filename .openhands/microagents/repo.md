# United-Companies repository overview

This repository contains DriverPortal — a multi-platform operations suite for logistics/fleet management. The primary Android app (Jetpack Compose, Kotlin 2.0, AGP 8.13, JDK 17) is under app/. There is an initial SwiftUI iOS port in ios/ (generated with XcodeGen) and two Electron desktop apps for Admin and Company dashboards in desktop-admin/ and desktop-company/. Backend/data flows integrate heavily with Google Apps Script endpoints (see GoogleSheetConfig.kt) and companion Apps Script projects in apps-script/, gps-apps-script/, and live-core/.

File structure (high-level)
- app/: Android application (Compose UI, Retrofit, location service). Tests in app/src/test and instrumentation tests in app/src/androidTest.
- ios/: SwiftUI iPhone app with XcodeGen project.yml and GitHub Actions workflow (.github/workflows/ios-build.yml) to build IPA.
- desktop-admin/ and desktop-company/: Electron-based desktop dashboards. See package.json scripts (start, dist).
- apps-script/, gps-apps-script/, live-core/: Google Apps Script sources and manifests (via clasp).
- docs/: Ops notes, runbooks, and architecture docs. backups/: point-in-time snapshots.

Common commands
- Android (from repo root): ./gradlew test to run unit tests; ./gradlew assembleDebug to build; ./gradlew connectedAndroidTest for instrumentation tests (device/emulator required). Open in Android Studio (JDK 17, SDK 34). For release signing, provide keystore.properties (ignored) as in app/build.gradle.kts.
- iOS: brew install xcodegen; cd ios && xcodegen generate; open DriverPortalIOS.xcodeproj in Xcode 15; adjust bundle id/team. CI: trigger the Build iOS IPA workflow and choose unsigned/signed modes (see repo secrets in the workflow).
- Desktop: cd desktop-admin (or desktop-company) && npm install && npm start to run; npm run dist to package with electron-builder.

Helpful notes for new contributors
- API endpoints live in app/src/main/java/com/driver/portal/network/GoogleSheetConfig.kt (Google Apps Script exec URLs). Change with care and keep encoding rules intact (see GoogleSheetConfigTest).
- Sensitive signing artifacts are .gitignored (keystore.properties, *.jks). Do not commit secrets. Large binary artifacts should be avoided in commits.
- Kotlin/Compose versions and Gradle wrapper are pinned; if Android Studio prompts for upgrades, coordinate via PR.
