# 3D in Reynard on visionOS: research

Status: research only, 2026-11-29. This builds on [VISIONOS_PLAN.md](VISIONOS_PLAN.md) and Thomas's `reddit-3d` repo (SpatialReddit). Claims marked *unverified* come from a single secondary source or weren't checked.

## TL;DR
- **reddit-3d is already most of the 2D→3D image feature.** Its viewer (`ViewerView.swift`: download → `Spatial3DImage` → `generate()`) and `MediaPayload` carry over unchanged. Only the trigger differs: WKWebView script messages there, GeckoView's context menu or a built-in add-on here. Pull the viewer into a shared Swift package used by both apps. Reynard then *is* reddit-3d's planned phase 5 "generic mode" for any site.
- **Video is the differentiator.** Safari has no 2D→3D video. Meta added *photo* conversion to its browser (May 2026). Only Android XR does system-wide real-time video conversion. Reynard already hands decoded video frames to the app process as IOSurfaces (`NativeLayerCA`, the `AVSampleBufferDisplayLayer` path). That is the exact point to split SBS stereo, or to run depth estimation and draw a stereo pair.
- **WebXR has a ready-made hook.** Gecko's external VR API (`gfx/vr/external_api/moz_external_vr.h`) is how Firefox Reality and Wolvic drove WebXR from an outside runtime, and it already has a `MacIOSurface` frame type. A visionOS backend is mostly app-side CompositorServices work. Gecko's WebXR is weakly maintained, though: off by default in this Firefox 161 tree, with the GeckoView bug still open. Do it later.

## What exists today

### Served 3D content: what Safari on visionOS supports (the bar to meet)
| Content | Safari visionOS | Gecko today |
|---|---|---|
| WebXR `immersive-vr` with gaze+pinch `transient-pointer` | On by default since visionOS 2 | Code present, `dom.vr.webxr.enabled=false`; no Apple backend |
| `<model>` (USDZ only, `model/vnd.usdz+zip`) | Shipped in visionOS 26; draft spec in the W3C Immersive Web CG | None |
| Spatial photo (MV-HEIC) in `<img>` | Flat inline, stereo in fullscreen | Flat |
| Spatial video (MV-HEVC) in `<video>` | Flat inline, stereo in fullscreen | Flat (base layer) |
| 180°/360°/Apple Immersive video (APMP metadata, also via HLS) | Wraps around in fullscreen | Flat |
| `<link rel="spatial-backdrop">` website environments | Developer flag in visionOS 26; reportedly on in 27 (*unverified*) | None |
| Spatial browsing (Reader-mode pages, large images → spatial scenes) | visionOS 26 | None |
| visionOS 27 `model.requestImmersive()` | Reported (*unverified*) | None |

Most real 3D on the web is still served the old way: glTF/GLB via three.js or `<model-viewer>`, SBS/TB stereo or equirectangular 180/360 MP4/HLS played through WebGL/WebXR players, and the occasional anaglyph. Browsers that care (Wolvic, Quest) add a manual **projection menu** (2D / SBS / TB / 180 / 360, auto for YouTube VR) rather than relying on metadata.

### Precedents
- **Wolvic** (Igalia; ex-Firefox Reality) is the only long-running Gecko XR browser. It is still active, with Gecko 1.9 and Chromium 1.3 released 2026-07-07. It draws 2D pages as flat or curved panels, has a projection menu for 360/SBS/TB video, and implements WebXR through Gecko's external VR API. Its Chromium build has moved ahead on WebXR features (AR, layers, hands). It's the best design reference, and it shows the Gecko WebXR caveat.
- **Meta Quest Browser** (PTC, May 2026): long-press any web image → "View in 3D", taking a few seconds; photos only. Instagram on Quest converts photos and Reels.
- **Android XR / Galaxy XR**: system-wide real-time auto-spatialization (Labs, April 2026). It works on the focused window, up to 1440p30, skips protected video, pauses under load, and reviews call it inconsistent.
- **No non-WebKit browser on visionOS found.** BrowserEngineKit is iOS/iPadOS, EU and entitlement-gated, so a sideloaded Gecko browser is unique there.

### 2D→3D apps on Vision Pro
- **Apple**: Spatial Scenes (visionOS 26) in Photos, Spatial Gallery and Safari spatial browsing. Images only. The same engine is exposed as `ImagePresentationComponent.Spatial3DImage.generate()`: a few seconds, on device only, not in the Simulator (reddit-3d confirmed error code 9 there). The output is an opaque component with head-motion parallax and isn't fed video. No Apple video conversion as of visionOS 27.
- **Real-time video, on device**: Moon Player, CineUltra, Screenlit (AI depth as a paid add-on). These are players, not browsers: you hand them a file or URL.
- **Offline**: Spatial Media Toolkit, Spatial Video Studio (cloud option), CosmiCut, Spatialy (cloud). Desktop: Owl3D (paid), iw3/nunif (MIT; also real-time desktop→headset streaming).
- **The gap:** nothing on visionOS converts video *inside web pages* while you browse. The YouTube app (Feb 2026) only plays existing 3D/VR180/360.

## Proposed design

### A. Served 3D content (ordered by value ÷ effort)
1. **Fullscreen hand-off for spatial and immersive media.** On `onFullScreen` for a `<video>` or `<img>` whose source is MV-HEVC/APMP/MV-HEIC, open a native viewer: `AVPlayerViewController` / `VideoPlayerComponent` for video, `ImagePresentationComponent` (spatial stereo mode) for photos. Questions: cookies and referrer for authenticated media (pass the session's cookies, or fetch through Gecko's network stack), and MSE/blob video, which can't be handed to AVPlayer. For those, use path 2 below. This matches Safari's behaviour with little engine work.
2. **Projection menu for in-page video (SBS / TB / 180 / 360 / 2D), Wolvic-style.** Tap the IOSurfaces Reynard already sends to `AVSampleBufferDisplayLayer` and draw them in RealityKit as a texture (`LowLevelTexture` or `TextureResource` updates). Use a ShaderGraph material with a camera-index switch for per-eye halves, on a quad (SBS/TB) or an inverted sphere/hemisphere in an ImmersiveSpace (180/360). This works for MSE/HLS/blob sources too, because it uses decoded frames. Auto-detect: APMP/`st3d`/`sv3d` box metadata where Gecko exposes it, YouTube's projection fields, otherwise a manual choice remembered per site.
3. **`<model>` polyfill.** A built-in add-on defines `HTMLModelElement`/`<model>` with the WebKit-shipped API surface (`ready`, `entityTransform`, `play/pause`). It shows a placeholder or the fallback child in the page, and a tap opens the USDZ in a RealityKit volume (`Model3D`). Only a few sites use `<model>`. Also add a "View in 3D" button on `<model-viewer>` / `.glb` links. glTF needs conversion to load in RealityKit (*unverified* for visionOS 27; check whether RealityKit or ModelIO loads glTF now, otherwise use GLTFKit2).
4. **WebXR `immersive-vr`.** Implement an external VR service in the app: CompositorServices `ImmersiveSpace` → write head and eye poses, projection and `transient-pointer` input into `VRExternalShmem` → blit Gecko's per-frame `MacIOSurface` into the layer renderer's drawables. Gecko-side work: enable `gfx/vr` for iOS (`moz.build` only builds the external path on Android now), turn on `dom.vr.webxr.enabled`, and add `transient-pointer` input, which Gecko lacks. Biggest effort. JIT-less mode will make heavy WebXR apps slow. Treat it as phase 3 or later.

### B. 2D→3D upscale
1. **Images (do first, mostly done).** Trigger from `ContentDelegate.onContextMenu`, which already gives `type == .image` and `srcUri`: add "View in 3D". Also a per-image button, from a generalized `spatial.js` shipped as a built-in add-on: largest image, best `srcset` candidate. Open reddit-3d's viewer. Fetch the bytes with Gecko's cookies and referrer (or read them from Gecko's cache) rather than plain `URLSession`, so logged-in and hotlink-protected images work. Later: an automatic mode on Reader-able pages like Safari's spatial browsing, using Gecko's Reader mode (`toolkit/components/reader`).
2. **Video, real time (the differentiator).** Pipeline in the app process, per decoded IOSurface:
   - Depth: Core ML **Depth Anything V2 Small** (Apple's official conversion, Apache-2.0, ~518×396 input, ~25–34 ms on M1/M3 Max and iPhone 15 Pro Max). Vision Pro speed is unmeasured, so benchmark it first. Optionally **Depth Anything 3 Small** (Apache-2.0, community Core ML). Run depth at reduced rate (e.g., 15 Hz) and resolution, and warp every frame.
   - Temporal stability: EMA/bilateral smoothing of depth across frames, plus scene-cut reset. Video Depth Anything Small (Apache-2.0) is temporally consistent but has no Core ML port; it's a later option.
   - Stereo synthesis: Metal DIBR with backward warp and simple hole fill (edge stretch / blur), giving left and right textures for the same RealityKit stereo material as A.2.
   - Comfort: cap disparity at about 1° (about 2% of image width for windowed viewing; Apple's SBS→MV-HEVC sample uses +2%). Add a user depth slider and limit how fast disparity changes.
   - Not possible: DRM (EME) video. Its frames aren't accessible, the same limit Android XR has.
3. **Video, offline (higher quality).** "Convert this video" → download → depth over the whole clip → stereo → MV-HEVC with spatial metadata via `AVAssetWriter` → plays as a real spatial video. This is reddit-3d's phase 4 plan, and it should share code.

### Shared code with reddit-3d
Pull these into a Swift package (e.g. `SpatialMediaKit`): `MediaPayload`, `ViewerView` (Spatial3DImage), the stereo-video RealityKit view and material, the depth+DIBR Metal pipeline, and the MV-HEVC writer. reddit-3d keeps WKWebView, its ad blocker and its Reddit DOM selectors. Reynard adds the GeckoView triggers and the IOSurface video tap. The in-page "3D button" script can stay mostly the same, with WebExtension messaging replacing `webkit.messageHandlers`.

## Suggested order
1. Reynard running natively on visionOS (VISIONOS_PLAN phase 1). `Spatial3DImage` is visionOS-only, so the iPad-compat build can't use it. Until the native build exists, keep improving the viewer in reddit-3d.
2. Image "View in 3D" via the context menu + the shared viewer package.
3. IOSurface video tap → RealityKit stereo material → SBS/TB/180/360 projection menu.
4. Benchmark DA-V2-Small on the Vision Pro, then real-time 2D→3D video.
5. Spatial/immersive fullscreen hand-off; `<model>` polyfill.
6. WebXR via external VR, if Gecko's WebXR proves workable.

## Open questions to check first
- Depth model latency on the Vision Pro (M2) at 256–518 px input, measured alongside a video decoding.
- Whether the remote compositor's video IOSurfaces can be read by Metal/Core ML in the UI process without a copy, and whether visionOS still sends video through `AVSampleBufferDisplayLayer` (or does WebRender composite it into a tile?).
- Whether Gecko's MP4 demuxer exposes `st3d`/`sv3d`/APMP/MV-HEVC signalling to content, for auto-detection.
- visionOS 27 Safari `requestImmersive()` and Web Environments status, from Apple/WebKit primary docs.
- Whether `ImagePresentationComponent` can display a stereo pair Reynard makes itself (spatial-stereo mode from an in-memory MV-HEIC), avoiding a custom material for still images.

## Sources (selected)
- WebKit `<model>`: https://webkit.org/blog/17118/a-step-into-the-spatial-web-the-html-model-element-in-apple-vision-pro/ ; WWDC25 "What's new for the spatial web": https://developer.apple.com/videos/play/wwdc2025/237/
- WebXR natural input: https://webkit.org/blog/15162/introducing-natural-input-for-webxr-in-apple-vision-pro/
- Spatial browsing: https://support.apple.com/en-am/124145
- Spatial3DImage: https://developer.apple.com/documentation/realitykit/imagepresentationcomponent/spatial3dimage
- visionOS 27 Safari (*unverified*): https://vr.org/articles/visionos-27-developer-features-safari-requestimmersive-spatial-web
- Gecko WebXR status: https://caniuse.com/webxr ; https://bugzilla.mozilla.org/show_bug.cgi?id=1419190
- Wolvic: https://opencollective.com/wolvic/updates ; https://github.com/Igalia/wolvic/releases
- Quest browser View in 3D: https://www.uploadvr.com/quests-latest-ptc-update-turns-web-photos-into-3d/
- Android XR auto-spatialization: https://support.google.com/android-xr/answer/17004031
- Moon Player: https://moonvrplayer.com/blog/184/how-moon-player-s-real-time-2d-to-3d-feature-redefine-the-vision-pro-experience
- iw3: https://github.com/nagadomi/nunif/blob/master/iw3/README.md
- DA-V2 Core ML: https://huggingface.co/apple/coreml-depth-anything-v2-small ; DA3: https://github.com/ByteDance-Seed/Depth-Anything-3 ; Video Depth Anything: https://github.com/DepthAnything/Video-Depth-Anything
- SBS → MV-HEVC: https://developer.apple.com/documentation/avfoundation/converting-side-by-side-3d-video-to-multiview-hevc-and-spatial-video
- Comfort limits: https://arxiv.org/abs/1703.04574
