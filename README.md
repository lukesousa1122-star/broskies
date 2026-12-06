# PS5-Inspired Launcher for iOS

A native SwiftUI launcher-style dashboard for iPhone. It provides a game library, editable game entries, favorites, recently played tracking, media shortcuts, a control-center sheet, and persistent appearance settings.

## Important platform boundary
This is a PS5-inspired *launcher interface*, not a PlayStation emulator. iOS apps cannot execute PS5 games locally. The Play button only opens a configured URL scheme or HTTPS destination. For Remote Play, install and configure the official supported app separately; add its documented launch URL only if that app supports one. The launcher does not bypass platform restrictions or licensing.

## Project layout
- `PS5InspiredLauncher/Models` — game model and launch types
- `PS5InspiredLauncher/Stores` — persistent library and settings
- `PS5InspiredLauncher/Views` — dashboard, details, add-game form, control center
- `PS5InspiredLauncher/Utilities` — shared helpers
- `PS5InspiredLauncher.xcodeproj` — Xcode project

## Build with Xcode
1. Open `PS5InspiredLauncher.xcodeproj` in Xcode on a Mac.
2. Select the app target and set your own unique Bundle Identifier.
3. Choose your iPhone or a simulator.
4. Set the Development Team under Signing & Capabilities.
5. Build and run. The project uses only Apple system frameworks; no third-party dylibs or plugins are bundled.

Minimum deployment target: iOS 16.0.

## Export and sign for KSign
1. In Xcode, choose **Product → Archive** using a generic iOS device destination.
2. In Organizer, choose **Distribute App → Custom** or export an IPA using a compatible signing workflow.
3. If exporting unsigned or ad-hoc for later signing, follow the current KSign import/signing instructions and use a provisioning profile that matches the bundle identifier and device.
4. KSign signing success depends on a valid certificate/profile and iOS compatibility. This project cannot include your personal signing credentials.

## Frameworks and dependencies
Linked system frameworks are resolved by Swift/Xcode automatically:
- SwiftUI
- UIKit
- Foundation
- AVFoundation is not currently required by the implementation
- CoreGraphics / QuartzCore are available through system SDK dependencies
- StoreKit and WebKit are not needed by this build

No existing dylibs, injected libraries, plugins, or resource bundles are required or included. Do not add arbitrary dylibs: they must be built for the correct architecture, deployment target, and signing configuration.

## Current limitations
- Artwork tiles are generated with native gradients and shapes; custom image artwork import is not yet implemented.
- Friends, notifications, downloads, audio, and brightness tiles are local UI controls/placeholders; iOS does not grant system-wide control of those settings to ordinary apps.
- Game import is manual metadata entry; it does not scan installed apps (iOS sandbox restriction).
- Media shortcuts open public destinations or app URL schemes where supported.
- This environment did not run Xcode, so the project has not been compiled or device-tested here.

## Build the real unsigned IPA without owning a Mac

This repository includes `.github/workflows/build-unsigned-ipa.yml` for a hosted macOS/Xcode build. It compiles the actual Swift app for iPhone/iPad and packages the resulting app binary into an unsigned IPA; it does not create a fake executable.

1. Create a GitHub repository and upload/push this project folder to it.
2. In the repository, open **Actions → Build unsigned iOS IPA → Run workflow** (or push to `main`/`master`).
3. Wait for the macOS build to finish. If it fails, open the failed workflow run and inspect the Xcode error in its log.
4. Under the successful run's **Artifacts**, download `PS5InspiredLauncher-unsigned-IPA` and extract the ZIP artifact. It contains `PS5InspiredLauncher-unsigned.ipa`.
5. Import that IPA into KSign and sign it using a valid certificate and provisioning profile compatible with the app's bundle identifier and your device.

The workflow produces an **unsigned** IPA. It cannot include your personal signing credentials, and KSign still needs a compatible signing setup. Change `com.example.PS5InspiredLauncher` to a unique bundle identifier before signing if your certificate/profile requires one. This workflow has been added but cannot be executed from this environment; a successful GitHub Actions run is required before an installable signed app exists.
