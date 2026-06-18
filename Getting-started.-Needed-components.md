The following guide summarizes our **recommended setups** based on our experience and community feedback.  

Because no one pays us for continuous hardware testing, and we have no connections with the manufacturers of this equipment and they can change the specifications of a given product at any time **we do not provide any guarantee that this set will work without issues in your case. Although it may probably allow you to avoid many costly mistakes with sets that will definitely not work.**

---

## 💻 Hosting device

| Platform | System |
|------------|-------|
| Any modern PC with x64 Intel/AMD | Windows/Linux |
| Apple computer x64/arm64 (M1-M4) | macOS |
| SoC x64: Intel N100 | Windows/Linux |
| SoC ARMv8: Raspberry Pi 4/5 (≥1 GB RAM) | Linux |

The cheapest N100 models may be louder than the RPi 5 with active cooling, but HyperHDR itself won't push the system to that level of load. However, the N100 is significantly faster than the RPi5 in our video processing. Although HyperHDR can run even on the RPi Zero, we definitely recommend and focus exclusively on using at a minimum a Raspberry Pi 4 equipped with the crucial USB 3.0 port.  

**Important ⚠️: HyperHDR does not officially support Raspberry Pi 3 and Raspberry Pi Zero 2 W for USB grabber setups.** These boards use the legacy DWC2 USB controller, which is known to cause issues with some UVC capture devices, resulting in corrupted colors or incorrect V4L2 control values. As the problem originates in the Raspberry Pi USB/kernel stack and remains unresolved, reliable operation cannot be guaranteed.

For Raspberry Pi, use only the original power supply. I have seen too many cases where users got into serious trouble using LED power supplies or cheap phone chargers to power them.

---

## 💡 LED Components

| Component | Recommendation | Notes |
|------------|----------------|-------|
| **LED Strip** | `SK6812` | RGBW Cold White version, 5V |
| **LED Power Supply** | `MeanWell` | Avoid no-name or products from AliExpress⚠️ |
| **supportive LEDs** | `Philips Hue lamps` | Use the genuine Hue Bridge in direct Entertainment mode and avoid ZigBee knock-offs or Home Assistant integrations for best experience. |

---

## 🛠️ LED Controller (USB)

| Type | Recommended Boards | Notes |
|------|--------------------|-------|
| RP2040 **With built-in level shifter** | - Adafruit **Feather RP2040 Scorpio**<br>- Adafruit **ItsyBitsy RP2040**<br>- Pimoroni **Plasma 2040**<br>- Pimoroni **Plasma Stick 2040 W** | Easiest, best stability and integration |
| **Generic RP2040 + external level shifter** | Any RP2040-based board + external 3.3V to 5V level shifter (ex. Adafruit 6066) | More wiring required, avoid slow I2C level-shifters |

> [!TIP]  
> The **Raspberry Pi 5** similar to RP2040 has a built-in a PIO co-processor and it can be used via GPIO.  
> Support will be officially added in **HyperHDR v22** (already available for testing).  Still it operates only at 3.3V.  
  
  
---

## 🟢 Typical hardware setup: USB grabber + external HDMI splitter

You’ll need a **reliable HDMI splitter or matrix**. Based on our own experience, the only brand we can recommend is Ezcoo. Especially if you care about any Dolby Vision support (LLDV only).  

| Type | Notes |
|------|--------------------|
| EZ-SP12H2 | 4K60, HDCP, HDR, LLDV |
| EZ-SP12H21 | 4K120, HDCP, HDR, LLDV, VRR, CEC |

You should connect the TV to Ezcoo Output 1 and the grabber to Output 2. Disable the scaler for Output 1 and enable it for Output 2. Make sure the Ezcoo is set to EDID copy mode.

Enabling the scaler will allow you to adjust the video stream at its output to match the capabilities of the capture device, including, for example, changing 4K60 to 1080p60 (or 4K120 to 1080p120, if both the scaler and the grabber support it).

Compatible grabbers in this setup

| Category | Model | Specs / Notes |
|-----------|--------|---------------|
| 🏆 **High‑End** | `UGREEN 25173` | SDR/HDR, 4K60/1080P240, VRR, P010 codec<br/>The P010 codec makes a huge difference<br/>P010 works only in Windows and Linux with patched kernel |
| ⚙️ **Lower‑End** | `MS2130` | SDR, max 4K30, officially it's an HDMI 1.4b grabber<br/>With a help from HDMI splitter: HDR and limited support for 1080p120<br/>Flash our **tested firmware**. Factory firmware colors may be broken |

For the Raspberry Pi, we provide a ready-to-use SD card image with a pre-patched kernel (based on Raspberry Pi OS) that supports the grabber’s P010 codec out of box.

---

## 🟡 Hardware all-in-one setup: USB Grabber with built-in splitter (no HDCP)

| Category | Model | Specs |
|-----------|--------|-------|
| 🏆 **High-End** | `UGREEN 25173` | SDR/HDR, 4K60/1080P240, VRR, P010 codec |
| ⚙️ **Lower-End** | `MS2131` | SDR, max 4K30, HDMI 1.4b only |
  
> [!WARNING]  
> Make sure that your source platform allows you to disable HDCP. Due to licensing restrictions, no modern grabber openly supports video capture if the HDMI signal is protected by HDCP. For HDCP support you need an external HDMI splitter/matrix.  
  
  
---

## 🔴 Software only grabbers: if you don’t want to use a USB grabber

|       Category       | Platform | Description |
|----------------------|---------|-------------|
| 🏆 **High-End** | **Windows** | **DirectX grabber** with HDR support:<br/>HyperHDR custom implementation using **Pixel & Vertex Shaders** |
| ⚙️ **Lower‑End** | **Linux** | Supported but Wayland is much less reliable here than Windows10/11<br/>Many performance and compatibility issues compared to Windows |
| ⚙️ **Lower‑End** | **macOS** | Core Graphics (CGImage) screen capture |
  
> [!WARNING]  
> Software grabbers can interfere with video players or games, breaking hardware acceleration or reducing performance. HDCP-dependent streaming applications won’t work and will result in a black screen when capturing. Software grabbers are inferior to hardware solutions.
