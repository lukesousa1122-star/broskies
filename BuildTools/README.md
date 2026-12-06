# IPA packaging

Run `./BuildTools/build_unsigned_ipa.sh` on macOS with Xcode and the iOS SDK installed.

The script compiles the iOS device app with code signing disabled, copies the resulting
`PS5InspiredLauncher.app` into `Payload/`, and creates `build/PS5InspiredLauncher-unsigned.ipa`.
Import that unsigned IPA into KSign and sign it with a provisioning profile/certificate
that matches the app's bundle identifier.

## IPA / app bundle layout

```text
PS5InspiredLauncher-unsigned.ipa
└── Payload/
    └── PS5InspiredLauncher.app/
        ├── Info.plist
        ├── PS5InspiredLauncher
        ├── Assets.car
        └── [Frameworks/ only if real embedded frameworks are added]
```

This project currently links Apple-provided system frameworks through the iOS SDK.
System frameworks are supplied by iOS and must not be copied into the app bundle.
There are no third-party dynamic libraries, frameworks, or plugins in the current
implementation, so the app's `Frameworks/` directory may be absent. Do not add dummy
frameworks or dylibs: only embed genuine dependencies that are required and signed
correctly.
