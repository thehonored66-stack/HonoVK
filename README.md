# HonoVK

**Custom Android Vulkan Driver based on Mesa PanVK.**

HonoVK is an experimental custom Vulkan driver project based on Mesa PanVK, focused on Mali GPUs and Android devices.

---

## Overview

HonoVK aims to explore, improve, and expand Vulkan support for Mali GPUs on Android through custom driver development and testing.

---

## Key Features (v1.1.0)

* **Selective AFBC (Arm Frame Buffer Compression):** Re-enables AFBC compression for internal GPU textures and render targets to reduce memory bandwidth pressure and boost FPS in 3D games, while keeping AFBC disabled exclusively on the WSI / Swapchain path.
* **MediaTek Gralloc / HWC White Screen Fix:** Forces linear memory allocation on Android `AHardwareBuffer` (`vk_android.c`) alongside WSI AFBC restrictions, resolving per-frame white flashes and display artifacts without requiring *"Disable HW overlays"* in Android Developer Options.

---

## Compatibility

* **GPU target:** ARM Mali-G57 MC2
* **Device tested:** Samsung Galaxy A17 5G
* **Android:** Android 16
* **Driver API:** Vulkan 1.3.370
* **Status:** Experimental

*Compatibility with other Mali GPUs and Android devices has not yet been established.*

---

## Downloads

Download the latest compiled driver from the [Releases](https://github.com/thehonored66-stack/HonoVK/releases) page.

---

## Installation

1. Download the latest HonoVK package (`HonoVK-1.1.0.zip`).
2. Import the ZIP into a compatible Android Vulkan driver manager (such as Winlator).
3. Select **HonoVK 1.1.0**.
4. Test Vulkan applications and games.

*Installation requirements and compatibility may vary depending on the application and device.*

---

## Optional Tuning (2D Games)

For lightweight 2D games (such as *Katana ZERO*) where internal AFBC compression is not needed, you can disable AFBC per game by setting the following environment variable in your launcher/container:

* **Name:** `PANVK_DEBUG`
* **Value:** `noafbc`

---

## Project Status

HonoVK is an experimental project under active development. Features, compatibility, and performance may change between releases.

---

## Credits

* [Mesa 3D Graphics Library](https://mesa3d.org/)
* [PanVK](https://docs.mesa3d.org/drivers/panfrost.html)
* JimVulkan and contributors

---

## License

This project includes components under multiple open-source licenses. See `LICENSE` and the accompanying `NOTICE` files for details.
