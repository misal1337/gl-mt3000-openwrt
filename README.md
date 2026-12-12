# NeoPhoenix for the Beryl AX

> **Beryl AX (GL-MT3000)** firmware. Have a **Beryl 7 (GL-MT3600BE)**? Use [NeoPhoenix for the Beryl 7](https://github.com/misal1337/gl-mt3600be-openwrt) instead: the images are not interchangeable.

Open-source firmware for the **GL.iNet Beryl AX (GL-MT3000)** travel router: OpenWrt with a clean, familiar web interface, the same NeoPhoenix as on the Beryl 7. No GL.iNet software and no cloud services: the router contacts only what you turn on.

**Status: in preparation.** The first release will be **1.3**, matching the Beryl 7's version numbers. There is no image to download yet.

## How this repository works

NeoPhoenix has one source, in the [Beryl 7 repository](https://github.com/misal1337/gl-mt3600be-openwrt). This repository builds the Beryl AX image from it (the branch or tag in `SOURCE`) and holds the Beryl AX releases, so both routers get the same features and the same version numbers. The Beryl AX's dashboard updater looks for its updates here.

- [Flashing, recovery and going back to GL.iNet firmware](docs/recovery.md)

Licensed under GPL-2.0, like the source. "Beryl" is a GL.iNet product name, used only to identify the hardware; this project is not affiliated with or endorsed by GL.iNet.
