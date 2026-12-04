<div align="center">

<img src="docs/banner.jpg" alt="Glide: any mouse glides" width="720">

# Glide

**Smooth scrolling and programmable mouse buttons for macOS.**
A lightweight menu-bar app for any third-party mouse.

[![Latest release](https://img.shields.io/github/v/release/iumer/Glide?label=download)](https://github.com/iumer/Glide/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black?logo=apple)
![Swift](https://img.shields.io/badge/Swift-5.10%2B-F05138?logo=swift&logoColor=white)
![Universal](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

---

## Features

- **Smooth scrolling**: smoothness Off / Regular / High, speed Low / Medium / High, acceleration, reverse direction and trackpad-like scroll phases. Trackpads and the Magic Mouse are left untouched.
- **Scroll modifiers**: ⇧ horizontal · ⌥ precise · ⌃ swift · ⌘ zoom.
- **Buttons 3–12**: Click, Double Click or Hold → Back, Forward, Mission Control, App Windows, Show Desktop, Move Left/Right a Space, Middle Click, Look Up, or any keyboard shortcut. "Add Action" captures a button when you press it. Middle-drag still works.
- Launch at login, menu-bar toggles, and a warning when another mouse utility is running.

| Buttons | Scrolling |
|---|---|
| ![Button settings](docs/buttons.png) | ![Scroll settings](docs/scrolling.png) |

## Download & install

1. Download **Glide-1.0.0.dmg** from the [latest release](https://github.com/iumer/Glide/releases/latest) (universal: Apple Silicon + Intel, macOS 14+).
2. Open the DMG and drag **Glide** into **Applications**.
3. Glide isn't notarized by Apple (no paid developer account), so macOS blocks the first launch. Open it once, then go to **System Settings › Privacy & Security** and click **Open Anyway**. Or, in Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Glide.app
   ```
4. When asked, turn on **Glide** in **System Settings › Privacy & Security › Accessibility**. It needs this to read your mouse's scroll wheel and buttons. Glide starts working as soon as access is granted.

Glide lives in the menu bar (mouse icon). Click it for Settings, or to pause it.

## Build from source

Requirements: macOS 14+, Xcode 15.3+ (Swift 5.10+).

```bash
git clone https://github.com/iumer/Glide.git
cd Glide
scripts/build_app.sh --install   # self-tests → release build → sign → ~/Applications/Glide.app
.build/debug/GlideSelfTest       # 21 logic tests (scroll maths, click detection, settings)
```

Launch flags for testing: `--show-settings --tab general|buttons|scroll|about --no-prompt`

## Project structure

```
Glide/
├── Package.swift
├── Sources/
│   ├── GlideCore/        # Pure logic: ScrollAnimator, ClickDetector, GlideSettings
│   └── Glide/
│       ├── Engine/       # EventTap (HID tap on its own thread), ScrollController (120 Hz ease-out),
│       │                 # ButtonController, Actions
│       ├── App/          # AppKit menu-bar item, app lifecycle
│       └── UI/           # SwiftUI settings window
├── scripts/              # Build/sign script, icon generator, live and window-capture tests
└── docs/                 # Screenshots
```

## Acknowledgements

Inspired by [Mac Mouse Fix](https://github.com/noah-nuebling/mac-mouse-fix). Glide is an independent implementation written from scratch; no code from it is used.

## License

[MIT](LICENSE) © 2026 iUmer Farooq

---

<div align="center">Built by <a href="https://github.com/iumer">iUmer Farooq</a></div>
