# HonoVK

**Custom Android Vulkan Driver based on Mesa PanVK.**

HonoVK is an experimental custom Vulkan driver project based on Mesa PanVK, focused on Mali GPUs and Android devices.

---

## Overview

HonoVK aims to explore, improve, and expand Vulkan support for Mali GPUs on Android through custom driver development and testing.

---

## Key Features (v1.2.0)

* **CPU & Compiler Optimizations:** Compiled in `release` mode with `-O3`, **ThinLTO**, NEON vectorization, `-fomit-frame-pointer`, and `-march=armv8-a -mtune=cortex-a76` for lower CPU overhead while keeping full compatibility across all ARM64 devices.
* **Lock-Free Queue Submission & Expanded BO Pool:** Added a 32-slot atomic lock-free pool for `kbase` submissions and increased GPU buffer pool retention (`16 MB -> 64 MB`) to prevent kernel reallocation stalls in heavy 2D/3D scenes.
* **Faster Shader Compilation & Single-File Disk Cache:** Enabled `BIFROST_DBG_NOVALIDATE` by default, added a lockless fast-path for `bc_emu_refresh_begin`, and enabled `MESA_DISK_CACHE_SINGLE_FILE=1` on Android.
* **Selective AFBC & MediaTek Gralloc Fix:** Keeps AFBC enabled for 3D textures/render targets (`>= 256px`), uses native `U_INTERLEAVED` for small 2D sprites (`< 256px`), and enforces linear `AHardwareBuffer` (`CPU_READ_NEVER | CPU_WRITE_OFTEN`) with WSI AFBC disabled to eliminate white screen flashes on MediaTek devices without needing *"Disable HW overlays"*.

---

## Compatibility

* **GPU target:** ARM Mali Valhall (G57, G68, G77, G78, G610, G710) & Bifrost (G52, G71, G76)
* **Device tested:** Samsung Galaxy A17 5G (MediaTek Helio G99 / Mali-G57 MC2)
* **Android:** Android 16 (`minApi: 31`)
* **Driver API:** Vulkan 1.3.370
* **Status:** Experimental

*Compatibility with other Mali GPUs and Android devices has not yet been established.*

---

## Tested Games (Winlator)

* **Dead Space:** Improved FPS and frame pacing in heavy lighting/effects scenes with zero display artifacts.
* **Katana ZERO:** Smooth gameplay reaching 60 FPS with zero white screen flashes.

---

## Downloads

Download the latest compiled driver from the [Releases](https://github.com) page.

---

## Installation

1. Download the latest HonoVK package (`HonoVK-1.2.0.zip`).
2. Import the ZIP into a compatible Android Vulkan driver manager (such as Winlator).
3. Select **HonoVK 1.2.0**.
4. Test Vulkan applications and games.

*Installation requirements and compatibility may vary depending on the application and device.*

---

## Optional Tuning

* **Disable AFBC per game (Optional):** If needed for specific troubleshooting, set the following environment variable in your launcher/container:
  * **Name:** `PANVK_DEBUG`
  * **Value:** `noafbc`

---

## Project Status

HonoVK is an experimental project under active development. Features, compatibility, and performance may change between releases.

---

## Credits

* [Mesa 3D Graphics Library](https://mesa3d.org)
* [PanVK](https://mesa3d.org)
* JimVulkan and contributors

---

## License

This project includes components under multiple open-source licenses. See `LICENSE` and the accompanying `NOTICE` files for details.
