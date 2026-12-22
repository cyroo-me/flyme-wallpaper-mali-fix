# Meizu FlymeOS 8 Live Wallpaper — ARM Mali GPU Shader Fix

A root-cause analysis and OpenGL ES (GLSL) compatibility fix for Linuxct's Meizu FlymeOS 8 Live Wallpapers port (*Ancient Golden Lava*), resolving black-screen crashes on ARM Mali GPUs (MediaTek Helio & Samsung Exynos devices).

---

## Credits & Attribution
* Original Port: [Linuxct](https://xdaforums.com) — *[Meizu FlymeOS 8 Live Wallpapers XDA Thread](https://xdaforums.com)*
* GPU Compatibility Analysis & Fix: Usman ([@cyroo-me](https://github.com))

> Note: This repository documents the technical debugging process and shader syntax patch for educational purposes. No proprietary OEM APK binaries are hosted here—please download the original port from Linuxct's official XDA thread.

---

## Problem Description
When running the *Ancient Golden Lava* live wallpaper on devices powered by ARM Mali GPUs (tested on MediaTek Helio G99 / Mali-G57 MC2, and previously reported by users on Helio G80 / Mali-G52 and Exynos 9611 / Mali-G72), the wallpaper renders a solid black screen on launch while continuing to work normally on Qualcomm Adreno GPUs.  

### Logcat Crash Trace
Inspecting Android logcat revealed a GLThread OpenGL ES shader compilation failure inside assets/zsstereo/fragment_blur.glsl, assets/video/video_frag.glsl and assets/depthstereo/flagfortable.glsl:
  
E GLThread: Error Compiling shader0:21: L0002: Undeclared variable 'f'  
E GLThread: Error Compiling shader0:22: L0002: Undeclared variable 'f'  
E GLThread: Error Compiling shader0:23: L0002: Undeclared variable 'f'  
E GLThread: Error Compiling shader0:27: L0002: Undeclared variable 'f'  
---

## Root Cause Analysis
1. **Missing #version 300 es Directive:** Meizu's original GLSL shader code included **f** float suffixes unlike video_frag.glsl (which declares #version 300 es on line 1), fragment_blur.glsl omits a version header and defaults to GLSL ES 1.00.
2. **Invalid Float Suffix (f):** In C/Java, floating-point literals use an f suffix (e.g., -0.3f). In GLSL ES 1.00, the f suffix is invalid syntax.
3. Adreno vs. Mali Compiler Behavior:
   * Qualcomm Adreno drivers use a permissive shader compiler that silently ignores the f suffix.
   * ARM Mali drivers strictly enforce the OpenGL ES specification, treating f as an undeclared identifier and aborting shader compilation.

---

## The Fix
In fragment_blur.glsl (stored as string constants inside classes.dex), remove the f suffix from the #define floating-point values so they conform to standard GLSL ES syntax:

// Before (Crashes on ARM Mali GPUs)  
#define DARK_BRIGHTNESS -0.3f  
#define DARK_CONTRAST -0.1f  
#define DARK_TEMPERATURE -0.063f  
#define DARK_SATURATION -0.18f  
![error lines](screenshots/errorlines.jpg)

// After (Standard GLSL ES — Works on both ARM Mali & Qualcomm Adreno)  
#define DARK_BRIGHTNESS -0.3  
#define DARK_CONTRAST -0.1  
#define DARK_TEMPERATURE -0.063  
#define DARK_SATURATION -0.18  
### Results
* ARM Mali GPUs: Shader compiles cleanly with zero GLThread errors; *Ancient Golden Lava* renders smoothly at full frame rate.
* Qualcomm Adreno GPUs: Remains 100% compatible with identical visual output.

---

## Screenshots

| Before Fix (Black Screen) | Logcat GLThread Error | After Fix (Working on Mali-G57) |
| :---: | :---: | :---: |
| ![Black screen](/screenshots/before.jpg) | ![logcatscreenshot](screenshots/logcatreport.jpg) | ![fixed](screenshots/after.jpg) |

---

## Tools Used
* Android Logcat — Runtime exception & GLThread shader diagnostics
* MT Manager — DEX string inspection, GLSL shader patching, and APK re-signing
