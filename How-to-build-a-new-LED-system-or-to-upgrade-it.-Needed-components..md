<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html">1)&nbsp;Full version of this tutorial can be found on my blog</a><br />
[2) Required hardware components](How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#2-required-hardware-components)

[&nbsp;a) Device for hosting HyperHDR](How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2a)  
[&nbsp;b) Video components](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2b)  
[&nbsp;c) Choosing LED strip](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2c)  
[&nbsp;d) LED driver](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2d)  
[&nbsp;e) 3.3V to 5V level shifter](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2e)  
[&nbsp;f) Case for Raspberry Pi, ESP32 and two power supplies](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2f)  
[&nbsp;g) HyperSPI vs HyperSerialESP32](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2g)  
[&nbsp;h) How to solder the edges of LED segments](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter2h) :new:  
  
[3) Challenges in designing a new sk6812/ws2812b system](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter3)  
[4) Proposed solution: parallel multi-segment](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter4)  
[5) Things to consider for single or multi-segment](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter5)  
[6) Single-segment scheme for new LED system](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter6)  
[7) Multi-segment scheme for new or upgraded LED system](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter7)  
[8) Multi-segment HyperSerialESP32/HyperSPI firmware and HyperHDR configuration](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter8)  
[9) Important! Optimization of HyperSerialESP32/HyperSPI settings in HyperHDR](https://github.com/awawa-dev/HyperHDR/wiki/How-to-build-a-new-LED-system-or-to-upgrade-it.-Needed-components.#chapter9)  

<a name="chapter1"></a>
## 1) Full version of the tutorial  
The tutorial was originally posted on my blog and it can be found here: https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html

<a name="chapter2"></a>
## 2) Required hardware components
  
No matter if you use LEDs multi-segment or classic single-segment solution, you will need these main components: USB grabber (+ HDMI splitter for MS2109/MS2130), sk6812 LED strip, SN74AHCT125N level shifter with a socket, good LED power supply (e.g. Mean Well) with appropriate power, ESP32 or ESP32-S2 device. I recommend using a wooden frame to mount the LED instead of the TV, a prototype board to mount the ESP and level shifter on it. Of course, the multi-meter is also recommended for detecting short circuits and possible cold solder joints. If you use a frame, you can direct the LEDs at a certain angle: if the frame is close to the wall (~3-5cm) it can be even 45 degrees.<br /><br />
  
<a name="chapter2a"></a>
### A) Device for hosting HyperHDR  
  
Unfortunately, the situation with the availability of Raspberry Pi 4 has not improved yet. An increasingly important aspect when using HyperHDR is the presence of a USB3.0 port on the device. Let me just remind you that you can easily use HyperHDR even on a PC with Windows or Linux, on macOS or on various still cheap ARM-based TV boxes: I recommend especially those with Amlogic S905x3, more information can be found in my older posts on this blog. HyperHDR has very good compatibility with most of the newer builds of Armbian and Debian for various devices, especially the AARCH64 version.<br /><br />

<a name="chapter2b"></a>
### B) Video components  

For some time, HyperHDR has an automatic calibration of the HDR signal. This allowed for a fairly objective assessment of USB grabbers video quality using our HDR tone
 mapping. As you can read in this <a href="https://www.hyperhdr.eu/2022/04/usb-grabbers-hdr-to-sdr-quality-test.html">test</a>, MS2109 presented itself best. However, this required modifications to the brightness, contrast and saturation, which the manufacturer set well beyond the neutral settings. Which could be a problem e.g. if you are using HyperHDR on macOS as it is not possible to set them on this system.<br /><br />

Just before publishing this post, I received an improved version of this grabber: MS2130. It is a true USB3.0 cheap video grabber with factory neutral processing settings and no adjustments required. Still only HyperHDR allows you to use its capabilities optimally in terms of quality for SDR and HDR processing (yes, SDR is also affected because of YUV full range and FCC coefs). The results are sensational, although the grabber itself requires further testing and a full review will be published later. I recommend following this topic for more details: <a href="https://github.com/awawa-dev/HyperHDR/discussions/499">MS2130 link</a><br /><br />
  
No matter if you choose the proven MS2109 grabber or decide to experiment with the latest MS2130, you still need an HDMI splitter. I have two of them for a long time: FeinTech VSP01201 and Ezcoo EZ-SP12H2. Both work well, although there are some differences between them and as some users reported, the firmware update in the case of EZ-SP12H2 can be troublesome or even dangerous. Nevertheless, the manufacturer's efforts to support the product should be appreciated.<br /><br />
![obraz](https://user-images.githubusercontent.com/69086569/218762271-e1807264-64c5-4345-8525-723b8db375a7.png)
<br /><br />
  
<a name="chapter2c"></a>
### C) Choosing LED strip  
  
Currently, the best quality for our purposes is offered by the sk6812 RGBW cold white. If you are worried that the "Cold White" version of the SK6812 RGBW is bluish, this is completely false. You may experience such effect from RGB LED strips like ws2812b or APA102, but not from this RGBW LEDs version. We do not use LED strips for room lighting where warm color characteristic is preferred, but for precise Ambient Lighting. I know a lot of users choose the "Neutral White" version, but you also need to know that the our LED drivers do a lot of things underneath to try to fix the "Neutral White" unbalanced color profile and it is definitely not a good or "neutral" thing. I've both SK6812 version and can compare them side by side. Still whichever version you choose, the quality will be much better than with RGB LED strips such as ws2812b or clones of APA102.<br /><br>
You should read these market ads as:<br />
<ul>
  <li>SK6812 Warm White → "Orange" (avoid!)</li>
  <li>SK6812 Neutral White → "Warm"</li>
  <li>SK6812 Cold White → "Neutral" <b>(preffered)</b></li>
</ul><br />
  
<a name="chapter2d"></a>
### D) LED driver  
  
The recommended LED driver is ESP32 or ESP32-S2 Lolin mini device. Unless new models are released, the Arduino as an LED driver is a thing of the past, and the Esp8266 is slowly following the same path. Below are examples of boards that I work with on a daily basis and have the best support from my side: ESP32 MH-ET Live (CH9102x) and ESP32-S2 Lolin mini. This does not mean, however, that we limit ourselves to them: almost every board with similar parameters will be supported. The exception is bad designed or manufactured boards like the model described by our users: <a href="https://github.com/awawa-dev/HyperHDR/discussions/401#discussioncomment-4653269">link</a> and <a href="https://github.com/awawa-dev/HyperSPI/discussions/12#discussioncomment-4811000">link</a>. Such "optimization" of costs can happen even between successive revisions of the same model. Always check product reviews before buying from a particular retailer.<br /><br />
![1](https://user-images.githubusercontent.com/69086569/218763043-73c51d71-ff27-452a-9ca8-3813307dd129.png)
![2](https://user-images.githubusercontent.com/69086569/218763072-8cbb19ea-97a8-4b13-a1a9-09ba51cabf7a.png)

<br /><br />
  
Since the cost of transport is quite a large part of the total and takes a long time, I always order at least 2 ESP boards from Aliexpress, which gives me a spare in case one of them fails: damage in transit, bad flash memory or damage during soldering of pins can always happen. It's not a big deal as they usually cost around $2 to $4 only.<br /><br />

**Update:** support for Raspberry Pi Pico (Rp2040) boards has been added using my new project [HyperSerialPico](https://github.com/awawa-dev/HyperSerialPico). More details can be found here: [link](https://github.com/awawa-dev/HyperHDR/discussions/561). You can use it as a solid and cheap alternative to HyperSerialESP32 solution. **Some of rp2040 boards (e.g. selected Adafruit and Pimoroni boards) have already built-in 3.3V to 5V level shifter, which greatly simplifies the whole setup when HyperSerialPico is used!**
<br>
  
<a name="chapter2e"></a>
### E) 3.3V to 5V level shifter  

As it has been explained many times, the logic of the ESP32/ESP8266/ESP32-S2/Raspberry pi uses a voltage of up to 3.3V, while the driver in the LEDs works with a voltage of up to 5V. If we don't use 3.3V to 5V level shifter our solution will be out of technical specification and you can expect all sorts of problems: from LEDs not working at all, to occasional flashes or a complete "disco" effect. Similar symptoms can occur if you do not provide "common ground" between the driver/level-shifter and the LEDs. We recommend using a multi-channel level shifter: SN74AHCT125N/74AHCT125 with a socket which allows you to replace the chip if needed. You can find more here: <a href="https://github.com/awawa-dev/HyperHDR/wiki/Level-Shifter">link</a><br /><br />
Example: you can use the cut off legs of the resistors (thin wires) to make the paths on the PCB easier. Because I had a 2x8 IC socket and the level shifter is only 2x7, the first column of the socket is empty. For this particular multi/single-segment capable board and ESP32-S2 mini, the LED output is on GPIO16 and GPIO33 (requires a firmware compilation to set these GPIOs, which is explained later). The yellow pinout is optional and it's used for HyperSPI connection: if you don't use, you don't need to solder it:  

| ![shifter2](https://user-images.githubusercontent.com/69086569/219623891-261cfabd-b75f-4dc8-ad15-2e0f2bd39872.jpg) | ![shifter3](https://user-images.githubusercontent.com/69086569/219623930-cab79c9c-541a-4cf9-a20e-9d9ea0787047.jpg) |  
|-----------|------------|  

![shifter1r](https://user-images.githubusercontent.com/69086569/219623818-a2ab4187-4eee-4a94-bb46-5bc0c3c399af.jpg)

<br />
  
<a name="chapter2f"></a>
### F) Case for Raspberry Pi, ESP32 and two power supplies  

If you use a modular power supply, you must take special precautions and ensure that all high-voltage cables are securely fastened and insulated. The whole thing should be enclosed in a case while ensuring at least passive ventilation (ventilation holes). Never open it when the power cord is connected. I'm absolutely not encouraging anyone to follow this scheme as there is potential hazard related to the high voltage from the modular power supply. You can use a sealed laptop 5v power supply as an alternative. I never leave the system without attention and power it off with Power Cube Remote when not used.  The Rpi with Raspberry Pi OS is using the read-only system on SD card so it can withstand sudden powering off (read more [here](https://github.com/awawa-dev/HyperHDR/wiki/Raspberry-Pi-OS-read-only-mode) )  

In my project I used a Kradex Z17W case, screw-in copper sockets to attach the ESP32 and Raspberry Pi, screws to attach Mean-Well LRS-150F-5 power supply, IEC 320 3-pin 10A 250V sockets C14 input male plug with 1A fuse and a molex for the LED strip output (for higher currents you will need, for example, an XT60 connector or its equivalent). Raspberry Pi is using dedicated 2A USB power supply, not Mean-Well.  

| <a href="https://user-images.githubusercontent.com/69086569/218791783-af024501-8982-4fa1-8a6e-c1d53eb7d5d6.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/218791783-af024501-8982-4fa1-8a6e-c1d53eb7d5d6.jpg"></a> | <a href="https://user-images.githubusercontent.com/69086569/218791772-00ab0674-e782-40a0-ab2d-ea3aad2a0188.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/218791772-00ab0674-e782-40a0-ab2d-ea3aad2a0188.jpg"></a> |
|-----------|:------------:|
| <a href="https://user-images.githubusercontent.com/69086569/218791732-573831f7-c44f-4101-9516-be6a426e9142.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/218791732-573831f7-c44f-4101-9516-be6a426e9142.jpg"></a> | <a href="https://user-images.githubusercontent.com/69086569/218791716-2b8def7d-f4ed-4adc-b94b-adcb78448b94.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/218791716-2b8def7d-f4ed-4adc-b94b-adcb78448b94.jpg"></a>

<a href="https://user-images.githubusercontent.com/69086569/218791687-0d1eb9ab-e28c-4997-80d5-c2f3b5e3ee3c.jpg"><img width="800px" src="https://user-images.githubusercontent.com/69086569/218791687-0d1eb9ab-e28c-4997-80d5-c2f3b5e3ee3c.jpg" ></a>
  
  
<a name="chapter2g"></a>
### G) HyperSPI vs HyperSerialESP32 :new:  

<a href="https://github.com/awawa-dev/HyperSPI">HyperSPI</a> is by far the optimal solution: the SPI protocol is hardware accelerated and is much faster, so consumes much less system resources and provides lower latency than <a href="https://github.com/awawa-dev/HyperSerialESP32">HyperSerialESP32</a>, which involves the use of USB serial port drivers to communicate (but works over long distance even few meters). Contrary to appearances, it is also very easy to build because it requires the use of only 3-4 short 15-20cm dupont wires to connect the SPI interfaces and <b>the grounds</b>.<br><br>
But HyperSPI can only be used if the device offers an SPI interface and is supported by the operating system. In practice, this limits its use to the Raspberry Pi (and OrangePi as reported by users). An additional limitation for HyperSPI is the distance: it can only be used on very short distances of 15-20 cm from Raspberry Pi. Of course, if you have a supported device and the distance between it and the ESP will be short, you can use it as you want with either <a href="https://github.com/awawa-dev/HyperSPI">HyperSPI</a> or <a href="https://github.com/awawa-dev/HyperSerialESP32">HyperSerialESP32</a>.  
  
**Update:** support for Raspberry Pi Pico (Rp2040) boards has been recently added using my new project [HyperSerialPico](https://github.com/awawa-dev/HyperSerialPico) More details can be found here: [link](https://github.com/awawa-dev/HyperHDR/discussions/561). You can consider it as an alternative to HyperSerialESP32 solution. Also Pico thanks to the PIO I/O coprocessor is able to produce a very high quality and precise signal, which is especially required for the Neopixel sk6812/ws8212b LED strips. **Some of rp2040 boards (e.g. selected Adafruit and Pimoroni boards) have already built-in 3.3V to 5V level shifter, which greatly simplifies the whole setup when HyperSerialPico is used!**


<a name="chapter2h"></a>
### H) How to solder the edges of LED segments :new:  

The cables for +5V and the ground should be thicker, e.g. typically 0.75-1.5mm<sup>2</sup> (depending on the predictable load), the signal cable can be very thin. Everyone can use their technique here, one that suits them. Start by applying tin to soldering points on LED strip.<br><br>
 
<a href="https://user-images.githubusercontent.com/69086569/221379938-7d83b177-af76-4201-b2aa-849c5db4e384.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/221379938-7d83b177-af76-4201-b2aa-849c5db4e384.jpg"></a>

For the data line I use thin copper solid wire aprox. 4-5cm length. I start by soldering one end of the wire to the first LED segment, I bend it and remove excess insulation and soldered it to the second LED segment. Then I cut the excess part of the wire with my wire cutting plier.Be careful because the wire can heat up to high temperatures when soldering so use some insulation and do not hold it with your bare fingers.Then I solder the cables connecting +5V and the grounds of LED segments as in the attached photo.  

<a href="https://user-images.githubusercontent.com/69086569/221379948-dea39d54-6eb2-4b4e-872c-1e39bf96aa90.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/221379948-dea39d54-6eb2-4b4e-872c-1e39bf96aa90.jpg"></a>

As you can see I also use 45° wooden strip attached to the wooden frame.  

| <a href="https://user-images.githubusercontent.com/69086569/221380008-1f2c7280-dc55-4d0e-bd7d-f81dbe45bd7b.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/221380008-1f2c7280-dc55-4d0e-bd7d-f81dbe45bd7b.jpg"></a>| <a href="https://user-images.githubusercontent.com/69086569/221380011-af28be68-dba7-4a27-801a-98a977169e58.jpg"><img width="400px" src="https://user-images.githubusercontent.com/69086569/221380011-af28be68-dba7-4a27-801a-98a977169e58.jpg"></a>|
|-----------|:------------:|  

  
<a name="chapter3"></a>
## 3) Challenges in designing a new sk6812/ws2812b system
  
Unfortunately, a certain disadvantage of Neopixel type LEDs like sk6812 is a rather slow data bus ~800KHz. This is especially true for RGBW LEDs because we need to send as much as 4 bytes of data for each LED and only 3 bytes in case of RGB ws2812b. This limits the maximum refresh rate. However, the latest versions of HyperSerialESP32 and HyperSPI offer HyperHDR a solution to this problem without compromising quality.<br /><br />

Since we can't increase the speed of the data bus, we have to work around this problem in a different way: split a long single LED strip into two smaller ones. In this way, each of them will have a separate data bus and will be able to be refreshed at twice as often as the original single and long LED strip. So far, the problem remained how to easily offer the configuration of such a solution and ensure perfect synchronization between both smaller segments? After all, we don't want both segments to render even slightly out of sync scenes or make the construction or configuration of such a system so complicated, that it will surpass the abilities of an average mortal.<br /><br />

<a name="chapter4"></a>
## 4) Proposed solution: parallel multi-segment
  
This is where the latest HyperSerialESP32 v9 and HyperSPI v9 come to the rescue with the true parallel multi-segment output. Just choose the solution that suits you better. Parallel multi-segment mode is currently supported only by ESP32 and ESP32-S2 (mini lolin). Unfortunately, today the Esp8266 is too limited to offer similar solution. Parallel multi-segment output means that the signal for both segments is sent at exactly the same time using ESP parallel I2S interface, so both segments are perfectly synchronized.<br /><br />

Parallel multi-segment not to be confused with WLED segments: it's a completely different solution that can't provide the same experience at all in terms of quality (DMA pre-fill mode to ensure smooth rendering) and synchronization of segments.<br /><br />
  
<a name="chapter5"></a>
## 5) Things to consider for single or multi-segment  
  
Is it worth building or upgrading your system to parallel multi-segment mode? You have to answer this question yourself, taking into account the parameters of your setup. It complicates a bit building and configuration of new setup compared to the single LED segment, but this is certainly the most optimal way to use sk6812 or ws2812b with HyperHDR. The benefits depend on whether you are using RGB or RGBW and how many LEDs you intend to use and start from 300 RGBW LEDs, for RGB this number is higher. Example results of maximum refresh rate:<br /><br />
<table style="border-collapse: collapse; border: 1px solid; font-family: Verdana; font-size: small;"><tbody><tr>
<th>Parallel multi-segment mode / Device</th>
<th>ESP32<br />MH-ET LIVE mini<br />@4Mb speed</th>
<th>ESP32-S2<br />Lolin mini<br />@5Mb speed</th></tr>

<tr>
<td>300LEDs RGBW<br />Refresh rate/continues output=100Hz<br />SECOND_SEGMENT_START_INDEX=150</td>
<td style="text-align: center;">100Hz</td><td style="text-align: center;">100Hz</td>
</tr>
<tr>
<td>600LEDs RGBW<br />Refresh rate/continues output=83Hz <br />SECOND_SEGMENT_START_INDEX=300</td>
<td style="text-align: center;">83Hz</td><td style="text-align: center;">83Hz</td>
</tr>
<tr>
<td>900LEDs RGBW<br />Refresh rate/continues output=55Hz <br />SECOND_SEGMENT_START_INDEX=450</td>
<td style="text-align: center;">55Hz</td><td style="text-align: center;">55Hz</td>
</tr>
</tbody></table><br /><br />
And if you dont use parallel multi-segment setup:
<table>
<tbody>
<tr>
<th>Single RGBW LED strip / Device</th>
<th>ESP32/ESP32-S2<br />HyperSerialESP32 v9</th>
</tr>
<tr>
<td>300LEDs RGBW<br />Refresh rate/continues output=83Hz</td><td style="text-align: center;">83Hz</td></tr>
<tr>
<td>600LEDs RGBW<br />Refresh rate/continues output=42Hz</td><td style="text-align: center;">42Hz</td></tr>
<tr>
<td>900LEDs RGBW<br />Refresh rate/continues output=28Hz</td><td style="text-align: center;">28Hz</td></tr>
</tbody>
</table><br /><br />

**And few words about Neopixel data line latency.**  

Let's calculate how long it takes to send LED color information over the Neopixel data line (800kHz).<br>
Single segment, sk6812 RGBW LEDs:<br>
<pre><code class="language-bash hljs">300 RGBW ⇒ 300 * 4 bytes ⇒ 300 * 4 * 8 bits ⇒ 9600 bits ⇒ 9600 / 800000 ⇒ 12 ms
600 RGBW ⇒ 24 ms
900 RGBW ⇒ 36 ms
</code></pre><br>
Multi-segment, sk6812 RGBW LEDs divided into two smaller segments:<br>
<pre><code class="language-bash hljs">300 (2x150) RGBW ⇒ 150 * 4 bytes ⇒ 150 * 4 * 8 bits ⇒ 4800 bits ⇒ 4800 / 800000 ⇒ 6 ms
600 (2x300) RGBW ⇒ 12 ms
900 (2x450) RGBW ⇒ 18 ms
</code></pre>
So the latency is two times smaller for the multi-segment setup. Neopixel LEDs render immediately upon receiving a reset pulse, which is a nice feature compared to SPI LEDs. 
<br><br>

<a name="chapter6"></a>
## 6) Single-segment scheme for new LED system  

  Many thanks for <a href="https://github.com/pavel-ponomarev">@pavel-ponomarev</a> for help with the diagrams. Connections between Rpi pinout and ESP pinout are needed only if you use HyperSPI. For HyperSerialESP32 only full USB connection between ESP and Rpi is neccesery.<br><br>

<a href="https://user-images.githubusercontent.com/69086569/218808738-8ff3393b-d5c6-4dce-8809-98bab492ac9c.png"><img width="800px" src="https://user-images.githubusercontent.com/69086569/218808738-8ff3393b-d5c6-4dce-8809-98bab492ac9c.png"></a>

<br>
The above Fritzing sketch is available <a href="https://disk.yandex.com/d/xpOkXHE68ZZabQ">here for download.</a><br><br>
  
You only need the already built firmware from the HyperSerialESP32/HyperSPI <i>Releases</i> section. Upload it to the ESP device and configure it according to the instructions you will find on the project homepages. For general HyperHDR setup instructions, see the <a href="https://github.com/awawa-dev/HyperHDR/wiki/Quick-start">HyperHDR wiki</a>. Then skip to <a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter9">"Optimizing HyperSerialESP32/HyperSPI chapter"</a>.<br /><br />
  
<a name="chapter7"></a>
## 7) Multi-segment scheme for new or upgraded LED system  

Upgrading your current setup to parallel multi-segment: depending on how it's built, you'll need to carefully physically separate the data lines in the middle of the LED strip to get two equal smaller segments. You don't need to break the existing +5V and ground lines, although it may give you more room to firmly attach the new data line. Connect a new data line cable at the beginning of the segment that no longer has a data input. After soldering, secure it mechanically permanently using e.g. hot glue. Make sure it is not touching/shorting adjacent ground or +5V lines. You don't use the SECOND_SEGMENT_REVERSED option described later when compiling your firmware for ESP driver. Remember that both data lines from the ESP/level-shifter to the LED strip should be fairly even and short.<br /><br />

<a href="https://user-images.githubusercontent.com/69086569/218809466-eea1e053-4fec-497e-b9ef-2a6d5530634d.png"><img width="800px" src="https://user-images.githubusercontent.com/69086569/218809466-eea1e053-4fec-497e-b9ef-2a6d5530634d.png"></a>
<br>
The above Fritzing sketch is available <a href="https://disk.yandex.com/d/WCqD77zB6SUs_g">here for download.</a><br><br>  

The construction of the new system is much simpler: from the LED strips you build two segments facing in opposite directions. The data lines cannot connect between them. One picture will replace many words (thank you <a href="https://github.com/awawa-dev/HyperSPI/discussions/12#discussioncomment-4874339">@pavel-ponomarev</a>).<br /><br />

  
<a href="https://user-images.githubusercontent.com/69086569/218809530-d67224d5-91f1-46aa-8940-80a4487c2289.jpg"><img width="800px" src="https://user-images.githubusercontent.com/69086569/218809530-d67224d5-91f1-46aa-8940-80a4487c2289.jpg"></a>

<br><br>

<a name="chapter8"></a>
## 8) Multi-segment HyperSerialESP32/HyperSPI firmware and HyperHDR configuration  

For multi-segment we need to compile our own HyperSerialESP32/hyperSPI firmware to take into account where the second segment starts and whether it is reversed (new setup) or not (upgrade of the old single to multi-segment). But don't worry: you don't need to install any application on your computer or have any programming skills to do it. The whole process takes only a few minutes and is completely online. All you need is a free Github account.<br><br>
  Follow the manual available <a href="https://github.com/awawa-dev/HyperSerialESP32/wiki">here</a> or <a href="https://github.com/awawa-dev/HyperSPI/wiki">here</a> and stop at step 5.<br><br>
For HyperSerialESP32 now we can increase in <i>platformio.ini</i> configuration file the default serial port speed: for ESP32 MH-ET Live (CH9102x) set <code style="background-color:LightGray;">&nbsp;4000000&nbsp;</code> and for ESP32-S2 Lolin mini set <code  style="background-color:LightGray;">&nbsp;5000000&nbsp;</code>. <font color="red">Remember than you need to use this new speed also in the HyperHDR Adalight driver instead of the default <code style="background-color:LightGray;">&nbsp;2000000&nbsp;</code> speed</font>. You don't need to change the serial port speed for HyperSPI.<br><br>
![speed](https://user-images.githubusercontent.com/69086569/218813246-65c9aab0-a531-463c-ba1b-999a4f335f97.png)
<br><br>
There are 3 options (append <code style="background-color:LightGray;">-D</code> prefix) when defining the second segment in HyperSerialESP32 and HyperSPI :<br>
<ul>  
  <li><code style="background-color:LightGray;">&nbsp;SECOND_SEGMENT_START_INDEX&nbsp;</code> start of the second segment, total number of LEDs in the first segment</li>
  <li><code style="background-color:LightGray;">&nbsp;SECOND_SEGMENT_DATA_PIN&nbsp;</code> this is the GPIO data pin for your second stripe. Recommend to use GPIO4.</li>
  <li><code style="background-color:LightGray;">&nbsp;SECOND_SEGMENT_REVERSED&nbsp;</code> if present, the second segment is reversed relative to the first one (new setup). We do not use this option if both segments have the same direction (upgrade of the old single-segment setup)</li>
</ul><br>
We find in the edited file sections suitable for our ESP (ESP32 and ESP32-S2 have separate sections) and the type of LEDs and define the second segment there.<br><br>For example, I have an SK6812 RGBW Cold White segment of 340 LEDs split into two 170 segments in opposite directions (new setup). I'm using ESP32 and HyperSerialESP32 and the LED output for the second segment is GPIO4.My setup would look like this: locate <code style="background-color:LightGray;">[env:SK6812_RGBW_COLD]</code> section for ESP32 and SK6812 RGBW Cold white. Append to build_flags my configuration:<br>
<code style="background-color:LightGray;font-size: 0.68em;">build_flags = ... ${env.build_flags} <span style="background-color:LightGreen;">-DSECOND_SEGMENT_START_INDEX=170 -DSECOND_SEGMENT_DATA_PIN=4 -DSECOND_SEGMENT_REVERSED</span></code><br><br>

![sk](https://user-images.githubusercontent.com/69086569/218813118-ff6d4409-d412-4f70-916f-11f71da302cd.png)
<br><br>
Another example, I have an WS2812B RGB segment of 500 LEDs split into two 250 segments in same direction (upgraded setup). I'm using ESP32-S2 mini and HyperSerialESP32 and the LED output for the second segment is GPIO4. My setup would look like this: locate <code style="background-color:LightGray;">[env:s2_mini_WS281x_RGB]</code> section for ESP32-S2 and WS2812B. Append to build_flags my configuration:<br>
<code style="background-color:LightGray;font-size: 0.8em;">build_flags = ... ${env.build_flags} <span style="background-color:LightGreen;">-DSECOND_SEGMENT_START_INDEX=250 -DSECOND_SEGMENT_DATA_PIN=4</span></code><br>

![ws](https://user-images.githubusercontent.com/69086569/218812998-46737fe4-a6e7-4d2c-81cc-4178609c0bb2.png)
<br><br>
Now you can commit changes to <i>platformio.ini</i> with the button at the bottom and wait a moment for Github Action to compile them, which is described in the next steps on the wiki. Download from Github Action the <i>zip</i> firmware package, unpack it and find the version you configured. Then follow the instructions on HyperSerialESP32 and HyperSPI to flash this firmware.<br><br>
  
Multi-segment in HyperHDR should be configured as one continuous segment. Everything is done in the HyperSerialESP32/HyperSPI software transparently and does not affect the configuration of the LED strip in HyperHDR which treats it in the same way as a single-segment. For example, if you have a multi-segment divided into two 250 LEDs segments you should configure it in HyperHDR as standard single LED strip of 500 LEDs. Check the <a href="https://github.com/awawa-dev/HyperHDR/wiki/Quick-start">HyperHDR wiki</a> for more details.<br><br>
  
<a name="chapter9"></a>
## 9) <font color="red">&nbsp;Important!</font> Optimization of HyperSerialESP32/HyperSPI settings in HyperHDR  

We cannot force the Neopixel sk6812/ws2812b LED strip to render more frames than its internal data line can handle. Therefore, to avoid dropped frames or their buffering, which can sometimes introduce a slight lag, you should set the maximum refresh in smoothing so that the LED strip is able to render.<br><br>
To do so, follow the instructions at <a href="https://github.com/awawa-dev/HyperSerialESP32#usage-in-hyperhdr">HyperSerialESP32</a> or at <a href="https://github.com/awawa-dev/HyperSPI#performance-output">HyperSPI</a>. <font color="red">Remember that you need to set color as an effect, not an animation like "Rainbow swirl" because they have predefined settings that you cannot change</font>. For HyperSerialESP32 you also need to have an 'Esp8266/ESP32 handshake' option enabled in HyperHDR Adalight driver.<br><br>
  
I will show on the example of HyperSerialESP32 how to do it. I have defined a single segment of 400 RGBW LEDs in HyperHDR. I enabled the 'Continues output' option in <i>Smoothing</i> configuration and run the color as an active effect according to the manual mentioned earlier. From the benchmarks in the table that can be found in <a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter5">this section</a>, I know that the expected maximum refresh rate is between 83Hz and 42Hz. So I set it now to the highest value for testing: 83Hz.<br><br>

![test1](https://user-images.githubusercontent.com/69086569/218810159-6c993854-5ac6-4c11-90f7-79973b4ba5ff.png)

<br><br>  
  
After a few seconds, I stop the LED device in the Remote section and find the actual refresh rate in the logs. The test should be carried out several times (enable and disable the LED strip again) to eliminate possible interference.<br><br>

![test2](https://user-images.githubusercontent.com/69086569/218810168-63a8adb8-d611-40ef-bd5c-28fdedc8499f.png)

<br><br>  
  
So I know that my LEDs can be refreshed with a maximum of 62Hz. If the value is greater than 100 for smaller configurations, it usually doesn't make sense to set it so high. I go back to the <i>Smoothing</i> settings and set the refresh according to the result. Then I disable the 'Continues output' option. That's it. The same procedure applies to a multi-segment setup, although of course you can expect a higher refresh rate.<br><br>

</font>