<div align="center">

# 🧊 RedMagic Liquid Glass — iOS 26 Liquid Glass for RedMagic 11 Pro

**LSPosed module that reskins RedMagic 11 Pro (NX809J) SystemUI into an iOS 26 Liquid Glass look — Control Center, detail panels, notification panel, slider lens and spring panel physics, with 7 independent toggles and 24 tunable optical / surface / spring parameters.**

[![Type](https://img.shields.io/badge/Type-LSPosed%20Module-orange?style=for-the-badge)](#)
[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Device](https://img.shields.io/badge/Tested%20On-RedMagic%2011%20Pro%20(NX809J)-1428A0?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/By-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

> **⚠️ Notice:** Unofficial / community project. Not endorsed by Nubia / RedMagic.

> [!NOTE]
> It has been confirmed by photos that it works on other Redmagic 11Pro devices.
> 
---

## 📸 Screenshots

### 🔔 Bildirim Paneli
![Bildirim Paneli](LiquidMagic/ScreenShots/BildirimPaneli.jpg)

### 🎵 Media Card
![Media Card 1](LiquidMagic/ScreenShots/MediaKart1.jpg)
![Media Card 2](LiquidMagic/ScreenShots/MediaKart2.jpg)

### ⚡ Quick Panel
![Quick Panel 1](LiquidMagic/ScreenShots/QuickPanel1.jpg)
![Quick Panel 2](LiquidMagic/ScreenShots/QuickPanel2.jpg)

### 🔊 Volume & Other Panels
![Volume Panel 1](LiquidMagic/ScreenShots/VolumePanel1.jpg)
![Volume Panel 2](LiquidMagic/ScreenShots/VolumePanel2.jpg)
![Other Panels 1](LiquidMagic/ScreenShots/SesVeDiğerPaneller1.jpg)
![Other Panels 2](LiquidMagic/ScreenShots/SesVeDiğerPaneller2.jpg)

### ⚙️ Settings Panel
![Settings Panel](LiquidMagic/ScreenShots/ÖnAyarPaneli.jpg)

## 📌 Overview
RedMagic Liquid Glass hooks `com.android.systemui` on REDMAGICOS 11.x (Android 16) and applies an iOS 26 Liquid Glass aesthetic to the Control Center (CC), detail panels (brightness / volume / media device), notification panel cards and QS sliders. Every feature is an independent toggle, and 24 optical / surface / spring parameters are adjustable via sliders in real time.

## 🎯 Why This Exists
* **Stock REDMAGICOS SystemUI** ships flat, hard-edged panels with no glass effect; the iOS 26 Liquid Glass look is absent on RedMagic devices.
* **Existing themes** usually replace the whole SystemUI and are hard to revert; this module targets **only the requested area** via independent toggles.
* **Parameter-level control:** blur, refraction, chromatic aberration, gloss, rim light, fresnel, bevel, depth, spring physics and more are individually tunable.

## ⚙️ What Was Patched / How It Works (Technical Breakdown)

### 1. Hook Target
* **Package:** `com.android.systemui`
* **Method:** LSPosed (Vector 2.2.x) Java hook — `scope.list` contains only `com.android.systemui`
* **Entry class:** extends `io.github.libxposed.api.XposedModule` (Vector-compatible)

### 2. Tune.java — Parameter Engine
* All Liquid Glass parameters are defined in `Tune.java` and stored in a `Map<String, String>`, editable from the UI.
* **24 tunable parameters** (defaults):

| Group | Parameter | Default | Meaning |
|---|---|---|---|
| **Optical** | `blur` | 5.32 | Background blur |
| | `refr_h` | 19.64 | Refraction index (horizontal) |
| | `chroma` | 0.44 | Chromatic aberration |
| | `sat` | 1.98 | Saturation |
| **Surface** | `gloss` | 131.20 | Gloss / reflection |
| | `magnify` | 0.096 | Magnify effect |
| | `rim` | 0.33 | Rim light |
| | `rimGain` | 0.60 | Rim light gain |
| | `fresnel` | 0.92 | Fresnel effect |
| | `bevel` | 0.92 | Bevel |
| **Depth** | `depth` | 0.92 | Depth effect |
| | `shade` | 0.15 | Shading |
| | `dim` | 0.04 | Dimming |
| **Edge** | `edge` | 9.55 | Edge thickness |
| | `edgeOver` | 9.87 | Edge overflow |
| | `edgeSat` | 1.50 | Edge saturation |
| **Veil** | `activeAlpha` | 0.42 | Active button opacity |
| | `detailVeil` | 0.30 | Detail panel veil |
| | `notifVeil` | 0.31 | Notification panel veil |
| **Background** | `bgBlur` | 0.33 | Background blur |
| **Spring physics** | `springSpeed` | 0.72 | Spring speed |
| | `springBounce` | 1.96 | Spring bounce |
| | `springStagger` | 80 | Spring stagger |
| **Quality** | `quality` | 2 | Render quality |

### 3. GlassShader.java — Shader Application
* Parameters from `Tune.java` are pushed into the GPU shader in `GlassShader.java` for real-time glass rendering.

### 4. Control Center
* Media player card, QS sliders (brightness / volume) and QS buttons are converted to Liquid Glass.
* Toggle: `Liquid Glass (Control Center)`

### 5. Detail Panels
* Media device card, brightness and volume detail screens become glass.
* Toggle: `Liquid Glass in Detail Panels` · veil: `detailVeil` (0.30)

### 6. Notification Panel
* Left notification panel cards and the media frame become liquid glass.
* Toggle: `Liquid Glass in Notification Panel` · veil: `notifVeil` (0.31)

### 7. Slider Liquid Lens (FILL_LENS)
* Fill edges of brightness/volume bars are bent with a glass-lens effect.
* Toggle: `Slider Liquid Lens (FILL_LENS)`

### 8. Springy / Wavy Panel Opening
* Rows open top-to-bottom with spring physics and rubber-band overscroll.
* Toggle: `Springy / Wavy Panel Opening` · params: `springSpeed` (0.72), `springBounce` (1.96), `springStagger` (80)

### 9. Live Glass Background
* A saturated, soft glass depth is applied behind the panel.
* Toggle: `Live Glass Background` · param: `bgBlur` (0.33)

### 10. Detailed Hook Logging
* Each hook's status is written to the module log screen for diagnostics.
* Toggle: `Detailed Hook Logging`

### 11. Quick Actions
* **Restart SystemUI** — restarts SystemUI (no reboot needed)
* **Reset to Defaults** — restores all toggles and slider values

## ✨ Key Changes Summary
| Component | Stock REDMAGICOS | RedMagic Liquid Glass |
|---|---|---|
| Control Center | Flat panel, hard corners | Liquid Glass media + sliders + QS buttons |
| Detail Panels | Standard cards | Glass look (brightness / volume / media) |
| Notification Panel | Flat cards | Liquid glass cards + media frame |
| QS Sliders | Flat fill | FILL_LENS glass-lens edges |
| Panel opening | Static | Springy / wavy + rubber-band |
| Panel background | Standard | Saturated glass depth |
| Optical parameters | None | 24 tunable params (blur, refr, chroma, gloss, rim, fresnel, bevel, edge, spring, …) |

## ⚠️ Hardware & Notes
* **Tested on:** RedMagic 11 Pro (NX809J), REDMAGICOS 11.x, Android 16
* **Root required:** Magisk / KernelSU + Zygisk + LSPosed (Vector 2.2.x)
* **Scope:** `com.android.systemui` only — do **not** tick System Framework or third-party apps
* **Known limits:**
  * ROM updates can change SystemUI classes → hook may break; disable module and wait for update
  * Very low opacity values can hurt readability; minimum bound recommended
  * Spring panel physics may conflict with some third-party launchers
  * High `quality` increases GPU load

## 🚀 Installation
1. **Requirements:** Root (Magisk/KernelSU), Zygisk enabled, LSPosed Vector 2.2.x installed
2. Install the APK (`com.clenix.redmagicglass`)
3. In LSPosed / Vector manager enable the module → tick **only `com.android.systemui`**
4. Reboot (or use "Restart SystemUI" inside the module)
5. Enable the toggles you want and tune the 24 parameters via sliders

## 🛠️ Build & Patch Context
```text
Target Device: RedMagic 11 Pro (NX809J)
Android:       16 / REDMAGICOS 11.x
Source App:    com.android.systemui (system)
Toolchain:     Termux ARM64 · OpenJDK 21 · Gradle 8.7 · aapt2 · d8 · apksigner
Build Script:  ~/build_redmagic_glass.sh
Key Files:     Tune.java (parameter engine), GlassShader.java (shader)
Sign Key:      ~/clenix.jks
� Credits & AcknowledgementsThis project is inspired by and builds upon concepts from:HyperSpring by olilio3 — Liquid glass control center and spring physics for HyperOS.Licensed under Apache-2.0.RedMagic Liquid Glass adapts those ideas for RedMagic 11 Pro (NX809J) / REDMAGICOS 11.x SystemUI.Notice: This product includes software developed by olilio3 (HyperSpring project), licensed under the Apache License, Version 2.0.⚠️ DisclaimerUse at your own risk: No responsibility for device issues, data loss or misuse.This is an unofficial community project; not endorsed by Nubia / RedMagic.SystemUI hooks can break on ROM updates; disable the module before updating.By: Clenix / Kahraman (KahramanEdit)Built on-device in Termux ARM64
