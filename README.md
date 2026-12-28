# Resident Evil Revelations 2 — Native Android Port (ARM64)

An unofficial **ARM64 (`arm64-v8a`) native Android port** of the Nintendo Switch edition of **Resident Evil Revelations 2** (Title ID: `010095300212A000`), powered by a custom native compatibility runtime (`dmcore` / `libdmhost`), a Vulkan renderer with `adrenotools` driver swapping, and a dedicated game-themed Android launcher.

> **Disclaimer:** This repository hosts the launcher/runtime wrapper and documentation only. **No copyrighted game files, ROMs, NSPs, or proprietary assets are included.** Supply your own legally obtained copy of *Resident Evil Revelations 2*. All titles, trademarks, and game assets belong to Capcom Co., Ltd.

---

## Screenshots

| Launcher UI | Cheat Popup Window |
| :---: | :---: |
| ![Launcher UI](https://github.com/user-attachments/assets/bc5da306-b59a-4467-903c-b7a4d35a2e4e) | ![Cheat Popup Window](https://github.com/user-attachments/assets/d854a7ed-1d38-4ae0-ac06-5f1cc34c6f68) |

| Gameplay 1 | Gameplay 2 |
| :---: | :---: |
| ![Gameplay 1](https://github.com/user-attachments/assets/9d767da4-04c5-4ae0-ac5b-07828e695d4d) | ![Gameplay 2](https://github.com/user-attachments/assets/9b469eb3-4d12-45e7-a4d4-f76a22d93429) |

---

## Key Highlights (v1.0.1)

* **Native ARM64 `-O2` Host & Stripped Binary:** Compiled with `-O2 -fno-strict-aliasing` across both `dmcore` and `dmhost_app`, stripping the packaged `libdmhost_010095300212a000.so` from **11.93 MB → 2.58 MB** (uncompressed, page-aligned) while preserving full unstripped symbols separately for debugging.
* **Direct `spv.zip` Streaming + Persistent `spv.idx` Index:** Streams shaders straight from the uncompressed `spv.zip` archive (~11.42 GiB) with zero extraction required. Builds a persistent read-only `MAP_SHARED` mmap index (`spv.idx`, `DMSZIDX1`) on first launch so subsequent boots skip rescanning the archive. Clearing the pipeline cache preserves `spv.idx`.
* **RAM-Aware Low-End Memory & Threading Controls:** Automatically scales in-flight GPU command chunks (`DM_VK_CHUNKS`) and image eviction budgets (`DM_VK_IMAGE_BUDGET_MB`) based on device RAM, with optional anti-OOM file-backed pools (`DM_VK_POOL_FILEBACK`) and experimental threaded `vkCmd*` recording (`DM_VK_RECORDER`).
* **Custom GPU Driver Manager (`adrenotools`):** Rootless import for Mesa Turnip / Qualcomm Adreno `.zip` drivers with automatic fallback to stock system Vulkan if initialization fails.
* **Built-In Atmosphère Cheat Engine:** Live ARM64 memory patching engine (`hle_cheats.c`) with automatic Build ID detection, File Mode fallback, bundled cheat support, custom `.txt` cheat importing, and non-clipping toggle cards.
* **Camera-Swipe Touchscreen Controls & Layout Editor:** First-run camera-swipe preset, tuned aiming curve, full drag-and-drop position editing, and automatic Bluetooth/USB controller detection.
* **Cutout-Safe, Non-Clipping Launcher UI:** Immersive edge-to-edge layout with scrollable top-anchored pages, wrapping multi-line driver strings, and clean display-cutout safe areas.

---

## Requirements

| Spec | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Android 10 (API 29) | Android 12–16 |
| **ABI** | `arm64-v8a` (64-bit ARM only) | `arm64-v8a` |
| **Graphics API** | Vulkan 1.1+ / OpenGL ES 3.0 | Vulkan 1.1+ (Adreno + Turnip supported) |
| **RAM** | 6 GB (with low-end tuning auto-enabled) | 8 GB+ |
| **Free Storage** | **35 GB+** (game data folder incl. `spv.zip`) | **40 GB+** fast UFS storage (headroom for `spv.idx`, shader cache & saves) |

---

## Complete Feature Reference

### Graphics, Shader Pipeline & Compatibility
* **One-Tap GPU Presets:** *Balanced (Default)*, *Stock Qualcomm Fix (Glow / Streaks)*, *Adreno 7xx / SD 8 Gen 2 Fix*, and *Mali / PowerVR Safe Mode (540p)*.
* **Per-Driver Pipeline Cache:** Separate binary pipeline cache per active Vulkan driver (isolated when `FPCR 0` is enabled), startup prewarm thread with crash-skip guard (`.making4` / `.skip4`), and **2 background async pipeline compiler threads** (`DM_VK_ASYNC_PIPE`, enabled by default).
* **Heavy Scratch Pipeline Eviction:** Tracks and evicts large Qualcomm driver scratch pipelines when idle (`DM_VK_PIPE_HEAVY`, enabled by default on Qualcomm drivers).
* **Low-End Memory & Threading (`Settings → Compatibility & Fixes`):**
  * **In-flight GPU chunks (`DM_VK_CHUNKS`):** *Auto (RAM)* (`6` on ≤4.5 GB, `8` on ≤6.5 GB), `6`, `8`, or `12`.
  * **Image eviction budget (`DM_VK_IMAGE_BUDGET_MB`):** *Auto (RAM)* (`512 MB` on ≤4.5 GB, `768 MB` on ≤6.5 GB, *Unlimited* on >6.5 GB), *Unlimited*, `512 MB`, `768 MB`, or `1024 MB`.
  * **Pool file-back / anti-OOM (`DM_VK_POOL_FILEBACK`):** *Off (Default)*, *Auto (Low RAM)*, *Texture Pools*, or *All Pools*.
  * **Threaded `vkCmd*` recorder (`DM_VK_RECORDER`):** *Off (Default)* or *On (Experimental)*.
* **Individual Vulkan Switches:** Sync safe mode (`DM_VK_SAFE`), BCn GPU block decode (`DM_VK_BC_GPU_DECODE`), render-target keep (`DM_VK_RT_KEEP`), framebuffer compression (`DM_VK_UBWC`), CPU vertex decode (`DM_VK_VTX_CPU`), Adreno 7xx position rows (`DM_VK_POS_ROWS`), copied depth workaround (`DM_VK_COPIED_DEPTH`), `FPCR 0` host rounding (`DM_VK_FP_HOST`), SPIR-V butterfly `ShuffleXor` (`DM_SPV_XOR`), and mip bias.
* **Cooling & Frame Pacing:**
  * *Balanced (Default):* `DM_SPIN_POLL=400`, `DM_YIELD_BACKOFF=350:500`
  * *Cool:* `DM_SPIN_POLL=500`, `DM_YIELD_BACKOFF=350:750`
  * *Max Performance:* `DM_SPIN_POLL=2000`, `DM_YIELD_BACKOFF=250:2000`
* **Display & Diagnostics:** Resolution selector (default 720p, 540p safe mode), Handheld / Docked operating mode, FPS limiter, screen scaling modes, FPS / telemetry OSD, **Clear Pipeline Cache** (keeps `spv.idx`), and **Export Session Log** (`RERev2_v1.0_Log_<timestamp>.txt`).

### Touchscreen Controls & Physical Gamepads
* **Default Camera-Swipe Layout:** Ships with `DmPadLayout = 1` (camera-swipe aiming) enabled on first launch while preserving your later customizations.
* **Tuned Aim Curve:** Custom aim responsiveness patch applied in `Gamepad.java` for smoother fine aiming on touchscreens.
* **Interactive Layout Editor:** Open **Pause → Controls → Edit touch layout** in-game to drag and reposition on-screen controls (`Movement Stick`, `D-pad`, `ABXY`, `L`, `ZL`, `R`, `ZR`, `L3`, `R3`, `Minus`, `Plus`, and `Pause`) with **Save**, **Restore Defaults**, and **Cancel without saving**.
* **Customization Options:** Touch controls visibility toggle, overall button scale (`DM_PAD_SCALE`), edge inset / vertical raise (`DM_PAD_INSET` / `DM_PAD_RAISE`), stick click toggles (`L3`/`R3`), ABXY positional mapping, and vibration / rumble gain (`DM_RUMBLE`, `DM_RUMBLE_GAIN`).
* **External Controllers:** Bluetooth and USB gamepads are supported automatically alongside the pause menu.

### Cheats (Atmosphère Engine)
* Accessible from the home screen via **CHEATS** with scrollable, multi-line wrapping entries and clear **ON/OFF** toggle pills.
* **Dual Backend:** Live ARM64 memory patching (`hle_cheats.c`, `DM_ENABLE_CHEATS=1`) with automatic **File Mode** fallback.
* **Build ID Matching & Custom `.txt` Files:** Automatically reads the running game Build ID, supports importing standard Atmosphère cheat `.txt` files, and includes a *Match Any Build ID* toggle (`DM_CHEATS_ANY_BUILD`) plus debug logging (`DM_CHEATS_DEBUG`).
* **Compatible Switch Cheat Categories (`010095300212A000` / Build ID `AEF8885AE0603C44`):** Standard Atmosphère codes supported by the engine include Infinite Health, Infinite Ammo, Infinite Explosive Bottles, Infinite Items, Instant Kill Enemy, Max BP, Skill Point Max, Low Mission Time, and 100% Accuracy & 0 Retries (toggle cheats individually rather than stacking conflicting codes).

### Saves & Mods (In Development)
* **Portable Save Manager:** Manage, import, and export game saves from the launcher.
* **RomFS Overlay / `MODS (DEV)`:** Foundation for `DM_ROMFS_OVERLAY` staging is wired into launch; the in-app **MODS (DEV)** manager is still under active development.

---

## Installation Guide

1. **Install the APK:** Download `ResidentEvilRevelations2-Port-v1.0.apk` from the **Releases** tab and install it on an Android 10+ (`arm64-v8a`) device with **35 GB+ free storage** (40 GB+ recommended).
2. **Prepare Your Game Folder (~35 GB+ total):** Place your legally extracted Switch game files into one folder on internal storage or SD card:
   ```text
   ResidentEvilRevelations2/
   ├── RomFS.img/
   └── spv.zip          # Keep uncompressed (~35.3 GiB); do NOT unzip
   ```
3. **Select Folder & Launch:** Open the app, grant **All Files Access**, tap **GAME DATA**, select your `ResidentEvilRevelations2` folder, and tap **PLAY**.
   * *First launch* builds `spv.idx` once next to `spv.zip`. Every launch after that maps the shader index immediately.

---

## Known Notes (v1.0.1)

* **`MODS (DEV)`:** Early-stage menu; keep disabled if troubleshooting texture or boot issues.

---

## Support & Bug Reports

* **Telegram Channel & Updates:** https://t.me/betax2
* **GitHub Issues:** https://github.com/Betax24/Resident-Evil-Revelations-2-Native-Android-Port/issues

When reporting a bug, export your session log from **Settings → Compatibility & Fixes → Export Session Log** and include your device model, SoC/GPU, RAM size, Android version, active Vulkan driver, and steps to reproduce.

---

Built & maintained by **Betax24**.
