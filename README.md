# projectM-iOS

A real-time music visualizer for iPhone and iPad, built on the [projectM](https://github.com/projectM-visualizer/projectm)
engine (MilkDrop-compatible presets) and rendered with ANGLE on Metal.

[Download on the App Store](https://apps.apple.com/app/id6833037520)

## Features

- Full-screen visualizations driven by in-app playback, the microphone, or system/app audio capture where iOS allows it
  (ScreenCaptureKit, iOS 27+).
- Preset browser, favorites and transitions; the full library of about 12,800 presets is an optional in-app purchase.
- Recording, sharing and show controls.
- Uses public Apple APIs only. The app collects no data: audio is processed in memory on the device, and the only
  network use is the App Store and optional OSC control on your local network ([privacy policy](docs/privacy-policy.md)).

Capture from other apps depends on iOS and on each source app. No particular app is claimed to work.

## Requirements

- iOS / iPadOS 26.0 or later
- To build: macOS with Xcode 27.2, [XcodeGen](https://github.com/yonaskolb/XcodeGen) 2.46, CMake and Python 3

## Building

```bash
git clone https://github.com/Coastrnaut/projectm-ios.git
cd projectm-ios
python3 scripts/setup_mac.py        # submodules, engine xcframework, xcodegen
open ProjectM-iOS.xcodeproj
```

[SETUP.md](SETUP.md) has the full procedure, including building ANGLE from source and setting your own signing team
in `Configs/Signing.local.xcconfig` (gitignored).

## Repository layout

| Path | Contents |
|------|----------|
| `Apps/` | The app (`projectM-iOS`) and the CaptureLab and RendererLab harnesses |
| `Packages/` | Swift packages: audio, capture, rendering, presets, show control and more |
| `Vendor/` | Submodules: projectM and ANGLE forks, preset packs |
| `specs/`, `.specify/` | GitHub Spec Kit specifications and the project constitution |
| `docs/` | ADRs, test reports, release notes and the original [design guide](docs/design-guide.md) |
| `scripts/` | Setup, build, compliance and device-test tooling |

## Testing

```bash
python3 scripts/test_scripts.py
python3 scripts/check_compliance.py
swift test --package-path Packages/AudioCore
```

CI runs on GitHub Actions ([ios-ci.yml](.github/workflows/ios-ci.yml)).

## License

This project is under the [MIT License](LICENSE). The projectM engine is LGPL-2.1 (see
[ADR-0005](docs/adr/0005-lgpl-compliance.md)), ANGLE is BSD-licensed, and each preset pack keeps its own license
([ADR-0007](docs/adr/0007-preset-library-licensing.md)).
