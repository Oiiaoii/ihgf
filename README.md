# Barry Playground (Android)
WebView app: offline Luau runner/debugger + offline 3D Studio (PC mode, Shift Lock, animations).
Build: push this folder to a GitHub repo -> Actions -> "Build Barry Playground APK" -> download artifact `BarryPlayground-APK`.
The page lives in app/src/main/assets/index.html (libs in assets/libs).

## 3D Studio (v1.9)
- Hitboxes: Ball/Cylinder are true round shapes, rotated parts use exact oriented boxes, fast falls use sub-stepping. Test/View tab -> Hitboxes draws the real collision shapes.
- Animation tab: keyframe editor for parts (position/rotation/size, loop, easing, auto-play). Plays in Play and Run; the player rides moving platforms.
- Test tab: Play, Play Here, Run (physics only), Stop, Hitboxes, Wireframe.
- Play emotes: Z wave, X dance, C cheer, V point (or the Emotes button).
- Explorer -> Lighting: ClockTime, Brightness, FogEnd, GlobalShadows, Ambient.
- Ctrl+C / X / V copy, cut, paste. Properties: Shape switcher, Mass, CastShadow, Rotate 90, Flip, Drop.

## Reliability fixes in this build
- 3D Studio now opens its shell immediately when tapped, instead of waiting for the Three.js load callback before showing the panel.
- Three.js loads from the bundled `assets/libs/three.min.js` first, with a CDN fallback; failures and initialization exceptions are surfaced in the Studio Output/HUD rather than silently leaving a blank screen.
- Added a resize fallback for WebViews without `ResizeObserver`.
- The GitHub Actions workflow checks required project/assets, installs the exact Android SDK packages, uses Gradle caching, builds the debug APK, and uploads it as `BarryPlayground-APK`.

## Compatibility note
This is a Roblox-inspired local 3D editor/simulator, not the official Roblox Studio or Roblox engine. It cannot provide every official Studio feature (for example, live Roblox publishing, real server/client execution, full Terrain tools, official Team Create, or the complete Roblox asset/plugin ecosystem) without Roblox's proprietary services and runtime. Existing local modeling, Explorer/Properties, scripting helpers, animation, lighting, and Play/Run simulation remain available.
