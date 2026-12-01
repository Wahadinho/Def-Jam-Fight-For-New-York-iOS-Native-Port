# iOS & iPadOS Technical Port Notes — Def Jam: Fight for NY

## 1. Vulkan / MoltenVK Static Linking & SDL3 UIKit
- Built SDL3 statically for iOS (`arm64`) with `-DSDL_VULKAN=ON -DSDL_METAL=ON` and linked `MoltenVK.xcframework`, `shaderc_combined`, `SPIRV-Cross`, and Apple frameworks (`Metal`, `QuartzCore`, `IOSurface`, `GameController`, `CoreHaptics`).

## 2. Unlocking Full 60 FPS (Eliminating the 30 FPS Swapchain Stall)
- **Problem:** Profiling showed GPU rendering took ~1.5 ms (`batch = 1.56 ms`), but `vkQueuePresentKHR` stalled for `29.91 ms` on `CAMetalLayer`, locking gameplay to 30 FPS.
- **Solution:** Changed `d3d8_vk.c` swapchain `minImageCount` to `3` (Triple Buffering) on iOS, set `CAMetalLayer.maximumDrawableCount = 3`, disabled background frame readback (`RECOMP_RECORD_FPS=0`), preserved single-core cooperative Xbox guest scheduling, and compiled with `-O3 -ffast-math`.

## 3. Shaped Liquid Glass Controls & Layout Editor
- Replaced heavy `UIVisualEffectView` blur layers with zero-overhead `CAShapeLayer` + `CAGradientLayer` action silhouettes (`Y` Punch, `X` Kick, `A` Grab, `B` Run, `RT` Block, `LT` Strong), grouped Left D-Pad and Right Analog Pad, explicit `SDL_AddGamepadMapping`, and persistent `hud_layout_v5.plist` storage.
