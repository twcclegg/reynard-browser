# Reynard on visionOS

Goal: run Reynard (Gecko) on Apple Vision Pro, first as the iPad app, then as a native visionOS app.

## Phase 0: iPad build on the headset
The iOS build (`TARGETED_DEVICE_FAMILY = 1,2`) can run on visionOS as a "Designed for iPad" app with no code changes.
- Install the device-signed iOS `Reynard.app` on the Vision Pro with `devicectl`.
- Check that the content and helper processes start. They are NSExtension app extensions (`Reynard Helper`, `OpenIn`), and "Designed for iPad" apps may not be allowed to spawn them.
- JIT: `JIT/RPPairing` debug-attaches to the tab processes through idevice. That may not work on visionOS, so test JIT-less mode first.
- Note what breaks: layout, keyboard, scrolling with pinch/gaze, media.

## Phase 1: native visionOS build
### Gecko
- New target triple `aarch64-apple-visionos`, Clang target `arm64-apple-xros27.0`, SDK `xros`.
- `patches/build/moz.configure`: teach the toolchain checks about the xros SDK and its min-version flag (`-mtargetos=xros…`), next to `--enable-ios-target`.
- Rust: visionOS is a tier-3 target, so it needs nightly with `-Zbuild-std=std,panic_abort`. `mc-avp-stereo/native/.cargo/config.toml` has a working setup, including the `thiserror` cfg workaround. Gecko's `--enable-bootstrap` toolchain is pinned to stable, so it needs an override.
- Add `XP_IOS`/`TARGET_OS_IOS` audits. 125 patch files key off iOS macros, and `TARGET_OS_IOS` is 0 on visionOS (`TARGET_OS_VISION` is 1). Most should become `TARGET_OS_IOS || TARGET_OS_VISION`, or Gecko's iOS defines should also be set on visionOS.
- gfx: WebRender over CAMetalLayer/CoreAnimation should work in a visionOS window. Check `gfx/layers` and `widget/uikit` for UIScreen-based scale and refresh-rate code.
- Separate obj dir: `obj-aarch64-apple-visionos` (the xcconfig `GECKO_DIST` then depends on the SDK).

### App
- Add `xros` to `SUPPORTED_PLATFORMS` and `TARGETED_DEVICE_FAMILY = 7`, or use a separate target if that's simpler.
- Replace iOS-only APIs. There are 43 hits for `UIScreen.main`, interface orientation, `UIApplication.shared.windows` and haptics in `browser/`. Use `traitCollection.displayScale`, window-scene geometry, and drop the haptics.
- Process model: confirm that NSExtension-based content processes work on visionOS (`extensionKit` vs `NSExtension`). This is the main unknown.

## Phase 2: spatial UI
- Toolbar and tab strip as ornaments; glass window background; hover effects on chrome controls.
- Multiple windows (one per scene) for tabs.
- Later: WebXR through an ImmersiveSpace + CompositorServices.

## Build machines
- The Gecko LTO build needs ≥32 GB RAM and ~40 GB disk, so build on the M5, not the 8 GB M1.
