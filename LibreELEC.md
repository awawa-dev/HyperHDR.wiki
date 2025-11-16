> [!IMPORTANT]
> HyperHDR has been officially included in the LibreELEC distribution so you can install it directly from the system.


I have prepared an official native LibreELEC HyperHDR v20beta addon for RPi4/5 and x86_64. Copy it on pendrive and just install via Kodi Addons (Kodi: System ⇒ Add-ons ⇒ install from zip file). It works right after installing, no need to manually modify system files/services. Note that you still need a USB grabber to capture video. LED drivers such as HyperSerialPico work fine.

----

# Download

Download ready to use add-ons for Raspberry Pi 4 and standard PC (x86_64) LibreELEC 12 platforms: [https://github.com/awawa-dev/LibreELEC.tv/releases](https://github.com/awawa-dev/LibreELEC.tv/releases)

You can find the add-on sources here on my LibreELEC 12 fork: [https://github.com/awawa-dev/LibreELEC.tv/tree/libreelec-12.0-hyperhdr](https://github.com/awawa-dev/LibreELEC.tv/tree/libreelec-12.0-hyperhdr)

----

# Compiling

If you need it for another platform, just build it yourself using my LibreELEC fork (actually my last commit which includes the HyperHDR add-on). Follow the general instructions from LibreELEC, e.g. to build an add-on for Raspberry Pi 4 you need these two commands:

LibreELEC 11:
```
PROJECT=RPi ARCH=arm DEVICE=RPi4 make image
PROJECT=RPi DEVICE=RPi4 ARCH=arm ./scripts/create_addon hyperhdr
```

LibreELEC 12:
```
PROJECT=RPi ARCH=aarch64 DEVICE=RPi4 make image
PROJECT=RPi DEVICE=RPi4 ARCH=aarch64 ./scripts/create_addon hyperhdr
```

PC(x86_64):
```
PROJECT=Generic ARCH=x86_64 DEVICE=Generic make image
PROJECT=Generic DEVICE=Generic ARCH=x86_64 ./scripts/create_addon hyperhdr
```

Sometimes it takes several executions to successfully build a base image: first command with 'make image', probably LibreELEC building nuances, it doesn't happen every time. The building process is intense and can take several hours! Although Ubuntu 22.04 LTS is not guaranteed by LibreELEC as a build host OS, it worked for me.

----

![obraz](https://github.com/awawa-dev/HyperHDR/assets/69086569/805691a0-f2f4-4e04-8609-a0400625f480)

![obraz](https://github.com/awawa-dev/HyperHDR/assets/69086569/ccd53f95-ebed-45de-8ef7-19ae63a60227)