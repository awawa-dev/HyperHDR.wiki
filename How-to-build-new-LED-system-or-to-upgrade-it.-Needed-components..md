1)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html">&nbsp;Full version of this tutorial can be found on my blog</a><br />
2)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2">&nbsp;Required hardware components</a><br />
a)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2a">&nbsp;Device for hosting HyperHDR</a><br />
b)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2b">&nbsp;Video components</a><br /> 
c)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2c">&nbsp;Choosing LED strip</a><br />
d)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2d">&nbsp;LED driver</a><br />
e)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2e">&nbsp;3.3V to 5V level shifter</a><br />
f)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter2f">&nbsp;Case for Raspberry Pi, ESP32 and two power supplies</a><br />
3)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter3">&nbsp;Challenges in designing a new sk6812/ws2812b system</a>  
4)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter4">&nbsp;Proposed solution: parallel multi-segment</a>  
5)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter5">&nbsp;Things to consider for single or multi-segment</a>  
6)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter6">&nbsp;Single-segment scheme for new LED system</a>  
7)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter7">&nbsp;Multi-segment scheme for new or upgraded LED system</a>  
8)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter8">&nbsp;Multi-segment HyperSerialESP32/HyperSPI firmware and HyperHDR configuration</a>  
9)<a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter9"><font color="red">&nbsp;Important!</font> Optimization of HyperSerialESP32/HyperSPI settings in HyperHDR</a><br /><br /><br />



<a name="chapter2" style="font-size: 1.5em; text-decoration: none;"><b>2) Required hardware components</b></a><br /><br />
  
No matter if you use LEDs multi-segment or classic single-segment solution, you will need these main components: USB grabber (+ HDMI splitter for MS2109/MS2130), sk6812 LED strip, SN74AHCT125N level shifter with a socket, good LED power supply (e.g. Mean Well) with appropriate power, ESP32 or ESP32-S2 device. I recommend using a wooden frame to mount the LED instead of the TV, a prototype board to mount the ESP and level shifter on it. Of course, the multi-meter is also recommended for detecting short circuits and possible cold solder joints. If you use a frame, you can direct the LEDs at a certain angle: if the frame is close to the wall (~3-5cm) it can be even 45 degrees.<br /><br />
  
<a name="chapter2a" style="font-size: 1.2em; text-decoration: none;">A) Device for hosting HyperHDR</a><br /><br />  
  
Unfortunately, the situation with the availability of Raspberry Pi 4 has not improved yet. An increasingly important aspect when using HyperHDR is the presence of a USB3.0 port on the device. Let me just remind you that you can easily use HyperHDR even on a PC with Windows or Linux, on macOS or on various still cheap ARM-based TV boxes: I recommend especially those with Amlogic S905x3, more information can be found in my older posts on this blog. HyperHDR has very good compatibility with most of the newer builds of Armbian and Debian for various devices, especially the AARCH64 version.<br /><br />

<a name="chapter2b" style="font-size: 1.2em; text-decoration: none;">B) Video components</a><br /><br />  

For some time, HyperHDR has an automatic calibration of the HDR signal. This allowed for a fairly objective assessment of USB grabbers video quality using our HDR tone
 mapping. As you can read in this <a href="https://www.hyperhdr.eu/2022/04/usb-grabbers-hdr-to-sdr-quality-test.html">test</a>, MS2109 presented itself best. However, this required modifications to the brightness, contrast and saturation, which the manufacturer set well beyond the neutral settings. Which could be a problem e.g. if you are using HyperHDR on macOS as it is not possible to set them on this system.<br /><br />

Just before publishing this post, I received an improved version of this grabber: MS2130. It is a true USB3.0 cheap video grabber with factory neutral processing settings and no adjustments required. Still only HyperHDR allows you to use its capabilities optimally in terms of quality for SDR and HDR processing (yes, SDR is also affected because of YUV full range and FCC coefs). The results are sensational, although the grabber itself requires further testing and a full review will be published later. I recommend following this topic for more details: <a href="https://github.com/awawa-dev/HyperHDR/discussions/499">MS2130 link</a><br /><br />
  
No matter if you choose the proven MS2109 grabber or decide to experiment with the latest MS2130, you still need an HDMI splitter. I have two of them for a long time: FeinTech VSP01201 and Ezcoo EZ-SP12H2. Both work well, although there are some differences between them and as some users reported, the firmware update in the case of EZ-SP12H2 can be troublesome or even dangerous. Nevertheless, the manufacturer's efforts to support the product should be appreciated.<br /><br />
<div class="separator" style="clear: both;">On the picture from left: MS2109, MS2130, FeinTech VSP01201 and Ezcoo EZ-SP12H2.<br/><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgR_0zxn0dqhdKKqK6aj9TZm3VRYI9A4ixS0f-aUkSeUGlHw7cOfdDskJjmRXZ--IH53p09bMhs-DD-bwHCHYY24MsNo9fdzGEBJuA3DAtBwQwivpDFXuc_lURGaT2YmtMxcaGC9jcpA6RQmoTX4OYEzrfogafZjAq5TvZg2AvKHFlKKdDngSthdpvOFw/s800/splitters.jpg" style="display: block; padding: 1em 0px; text-align: center;"><img alt="" border="0" data-original-height="400" data-original-width="800" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgR_0zxn0dqhdKKqK6aj9TZm3VRYI9A4ixS0f-aUkSeUGlHw7cOfdDskJjmRXZ--IH53p09bMhs-DD-bwHCHYY24MsNo9fdzGEBJuA3DAtBwQwivpDFXuc_lURGaT2YmtMxcaGC9jcpA6RQmoTX4OYEzrfogafZjAq5TvZg2AvKHFlKKdDngSthdpvOFw/s600/splitters.jpg" width="600" /></a></div>
<br /><br />
  
<a name="chapter2c" style="font-size: 1.2em; text-decoration: none;">C) Choosing LED strip</a><br /><br />  
  
Currently, the best quality for our purposes is offered by the sk6812 RGBW cold white. If you are worried that the "Cold White" version of the SK6812 RGBW is bluish, this is completely false. You may experience such effect from RGB LED strips like ws2812b or APA102, but not from this RGBW LEDs version. We do not use LED strips for room lighting where warm color characteristic is preferred, but for precise Ambient Lighting. I know a lot of users choose the "Neutral White" version, but you also need to know that the our LED drivers do a lot of things underneath to try to fix the "Neutral White" unbalanced color profile and it is definitely not a good or "neutral" thing. I've both SK6812 version and can compare them side by side. Still whichever version you choose, the quality will be much better than with RGB LED strips such as ws2812b or clones of APA102.<br /><br>
You should read these market ads as:<br />
<ul>
  <li>SK6812 Warm White → "Orange" (avoid!)</li>
  <li>SK6812 Neutral White → "Warm"</li>
  <li>SK6812 Cold White → "Neutral" <b>(preffered)</b></li>
</ul><br />
  
<a name="chapter2d" style="font-size: 1.2em; text-decoration: none;">D) LED driver</a><br /><br />  
  
The recommended LED driver is ESP32 or ESP32-S2 Lolin mini device. Unless new models are released, the Arduino as an LED driver is a thing of the past, and the Esp8266 is slowly following the same path. Below are examples of boards that I work with on a daily basis and have the best support from my side: ESP32 MH-ET Live (CH9102x) and ESP32-S2 Lolin mini. This does not mean, however, that we limit ourselves to them: almost every board with similar parameters will be supported. The exception is bad designed or manufactured boards like the model described by our users: <a href="https://github.com/awawa-dev/HyperHDR/discussions/401#discussioncomment-4653269">link</a> and <a href="https://github.com/awawa-dev/HyperSPI/discussions/12#discussioncomment-4811000">link</a>. Such "optimization" of costs can happen even between successive revisions of the same model. Always check product reviews before buying from a particular retailer.<br /><br />

<div style="text-align: center;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiAzam4u-aTcoJv-skeq2EAQ7mV7SNx96J0-MXMqs8ka09oOConpeM8fm1tma8mMHs5AuGoapxoydv9aqWig7NnO99dsRCXVYpfnasgPOhLFnc6QzsFc9rN5JotJ2f_v4AogthwzrBW40siE4YnGpbc99CIJgwHD54iRkEnWT7U-0lteBsskAyK2INMmg/s400/1.png"><img alt="" border="0" data-original-height="400" data-original-width="400" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiAzam4u-aTcoJv-skeq2EAQ7mV7SNx96J0-MXMqs8ka09oOConpeM8fm1tma8mMHs5AuGoapxoydv9aqWig7NnO99dsRCXVYpfnasgPOhLFnc6QzsFc9rN5JotJ2f_v4AogthwzrBW40siE4YnGpbc99CIJgwHD54iRkEnWT7U-0lteBsskAyK2INMmg/s320/1.png" width="320" /></a><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLWJ93hbY8JAwii_-ZXFUFQMCFNq_dwpoux5nc-bUl4G2KrIEklsVbEcYEMaTOV9AIrATQbMOENuEaC6_sKqNeX8HVwniZodR7Lvdgn6ePqPRzEyEoN3NSFXrgVaLW6NvT47gB-1VgYpbG14ukWUkXzdiK27EoOnrHj009fhd_zOlH2x_2Mt0NPDKvfQ/s400/2.png"><img alt="" border="0" data-original-height="400" data-original-width="400" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLWJ93hbY8JAwii_-ZXFUFQMCFNq_dwpoux5nc-bUl4G2KrIEklsVbEcYEMaTOV9AIrATQbMOENuEaC6_sKqNeX8HVwniZodR7Lvdgn6ePqPRzEyEoN3NSFXrgVaLW6NvT47gB-1VgYpbG14ukWUkXzdiK27EoOnrHj009fhd_zOlH2x_2Mt0NPDKvfQ/s320/2.png" width="320" /></a></div> <br /><br />
  
Since the cost of transport is quite a large part of the total and takes a long time, I always order at least 2 ESP boards from Aliexpress, which gives me a spare in case one of them fails: damage in transit, bad flash memory or damage during soldering of pins can always happen. It's not a big deal as they usually cost around $2 to $4 only.<br /><br />
  
<a name="chapter2e" style="font-size: 1.2em; text-decoration: none;">E) 3.3V to 5V level shifter</a><br /><br /> 
As it has been explained many times, the logic of the ESP32/ESP8266/ESP32-S2/Raspberry pi uses a voltage of up to 3.3V, while the driver in the LEDs works with a voltage of up to 5V. If we don't use 3.3V to 5V level shifter our solution will be out of technical specification and you can expect all sorts of problems: from LEDs not working at all, to occasional flashes or a complete "disco" effect. Similar symptoms can occur if you do not provide "common ground" between the driver/level-shifter and the LEDs. We recommend using a multi-channel level shifter: SN74AHCT125N/74AHCT125 with a socket which allows you to replace the chip if needed. You can find more here: <a href="https://github.com/awawa-dev/HyperHDR/wiki/Level-Shifter">link</a><br /><br />
<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhWWRMPFiLru7t51DVv9hPaLUbHs9MvjDlh__VO2ZIyDLoj2l0qEJnlip0X4bzWqOmOTf0IOQqMUebBE_nw04VwsznzTftG8Ab2828BnU_Fv5dhBUT1SlBC4jEXvqg7zu4YvC7mpa-zqdr7v5OrKvWChNsJdjFRRTIqiqE_lWDb_0199hKuyQ_3lpj_BQ/s835/level1.png" style="display: block; padding: 1em 0px; text-align: center;"><img alt="" border="0" data-original-height="835" data-original-width="631" height="400" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhWWRMPFiLru7t51DVv9hPaLUbHs9MvjDlh__VO2ZIyDLoj2l0qEJnlip0X4bzWqOmOTf0IOQqMUebBE_nw04VwsznzTftG8Ab2828BnU_Fv5dhBUT1SlBC4jEXvqg7zu4YvC7mpa-zqdr7v5OrKvWChNsJdjFRRTIqiqE_lWDb_0199hKuyQ_3lpj_BQ/s400/level1.png" /></a></div><br>
  
<a name="chapter2f" style="font-size: 1.2em; text-decoration: none;">F) Case for Raspberry Pi, ESP32 and two power supplies</a><br /><br />   
If you use a modular power supply, you must take special precautions and ensure that all high-voltage cables are securely fastened and insulated. The whole thing should be enclosed in a case while ensuring at least passive ventilation (ventilation holes). Never open it when the power cord is connected. In my project I used a Kradex Z17W case, screw-in copper sockets to attach the ESP32 and Raspberry Pi, screws to attach Mean-Well LRS-150F-5 power supply, IEC 320 3-pin 10A 250V sockets C14 input male plug with 1A fuse and a molex for the LED strip output (for higher currents you will need, for example, an XT60 connector or its equivalent). Raspberry Pi is using dedicated 2A USB power supply, not Mean-Well.<br><br>
<table style="border-collapse: collapse; border: 1px solid; font-family: Verdana; font-size: small;">
<tr>
<td>
  <a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEja7LvO13f9gndW3tW-KgH_V2RUQY_KYnpnSkv1E5GwwnouR8r-uey0ojkQC9D2_97u3Z9RXdvhDh20AUegTTMilFd1P1KCrSKaOcpHIvqueZ1rxLWCKiBOMXObgrdLOdm26CBFCOe9TOj_mulKQSfS4z3k5c6tCCZZMOiMFL68ynKGdNGaOv9E8Z2dhQ/s1824/mounting.jpg" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="400" data-original-height="1368" data-original-width="1824" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEja7LvO13f9gndW3tW-KgH_V2RUQY_KYnpnSkv1E5GwwnouR8r-uey0ojkQC9D2_97u3Z9RXdvhDh20AUegTTMilFd1P1KCrSKaOcpHIvqueZ1rxLWCKiBOMXObgrdLOdm26CBFCOe9TOj_mulKQSfS4z3k5c6tCCZZMOiMFL68ynKGdNGaOv9E8Z2dhQ/s400/mounting.jpg"/></a>
</td>  
<td>  
<a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhkIYx77BVmudvzGnG4y6EvWPOtQVk6zT4jcIu0TiPUxVCDP0bX9-Y7Oj_9yOe1l7Kwqss6ZofxP_1Y4yCutPQfs0GvM-HYpS34QmT1XxTUmYqqEMIRUwDMYfJCY6VjUnIdQO2RPDXf3M7prrxeZP9NFnaLkqzOAyhLduiA2qqo0_2SKBJpbuwiRVMwvw/s1824/boards.jpg" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="400" data-original-height="1368" data-original-width="1824" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhkIYx77BVmudvzGnG4y6EvWPOtQVk6zT4jcIu0TiPUxVCDP0bX9-Y7Oj_9yOe1l7Kwqss6ZofxP_1Y4yCutPQfs0GvM-HYpS34QmT1XxTUmYqqEMIRUwDMYfJCY6VjUnIdQO2RPDXf3M7prrxeZP9NFnaLkqzOAyhLduiA2qqo0_2SKBJpbuwiRVMwvw/s400/boards.jpg"/></a>
</td>  
  </tr>
  <tr>
    <td>
    <a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhjKwtoPgH48F3n1WYKGC8WOQO92OkEdmVvhBlPP7fJIhjOK3tMQVFlgCTi9-hvCxiSyAo6fMmOHILET2KrmCTmwrk8Aq0Yx8dtVSHEtqMVGPrm7MAyK_dYwjYHJu3JfjuLZv8sR-FyvG-Nm0e1zDbbLDQvAv_Y_iCLEn8tbZY2H7vIuhDvu5KtwTaYTQ/s1824/backplate.jpg" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="400" data-original-height="1368" data-original-width="1824" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhjKwtoPgH48F3n1WYKGC8WOQO92OkEdmVvhBlPP7fJIhjOK3tMQVFlgCTi9-hvCxiSyAo6fMmOHILET2KrmCTmwrk8Aq0Yx8dtVSHEtqMVGPrm7MAyK_dYwjYHJu3JfjuLZv8sR-FyvG-Nm0e1zDbbLDQvAv_Y_iCLEn8tbZY2H7vIuhDvu5KtwTaYTQ/s400/backplate.jpg"/></a>  
    </td>
    <td>
      <a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhOJtpBn2CtQVSJGtkuC1gZgRbOrdXUXPT-JwruLWHcNbXDj8eCi9-qFZIHlmyfow-4aX4zZtq9BxxDchMbAXhwBtidJASJ0a6tKm-VPE3JCTrdi3yXPFcwlKI7xypJzTRY6VmM6QbeRlEJXV3WaFutYdPpPANbr6-7J2gUbXOc4RqYruSF_H2OELvaWg/s1824/final.jpg" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="400" data-original-height="1368" data-original-width="1824" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhOJtpBn2CtQVSJGtkuC1gZgRbOrdXUXPT-JwruLWHcNbXDj8eCi9-qFZIHlmyfow-4aX4zZtq9BxxDchMbAXhwBtidJASJ0a6tKm-VPE3JCTrdi3yXPFcwlKI7xypJzTRY6VmM6QbeRlEJXV3WaFutYdPpPANbr6-7J2gUbXOc4RqYruSF_H2OELvaWg/s400/final.jpg"/></a>
    </td>
  </tr>
  </table><br><br>
<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiFq2wtyeF8O8pifUsxgLPYIRiDzftJQiTuP_jNw2ql8jYKgrOL-gU-Dv63oMHePVWbcjusjfC6XXdJFer6TWjWfFCJzuiIudALA7Nxr11dcB1d3EGOLHo8d-3KueV0YdY_MgGfG6PrlkVCVp19Z7d2GWwvnrntCkVKi6TEJTsZ2fKIDs4DDnoVliJEOA/s3648/all.jpg" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="600" data-original-height="2736" data-original-width="3648" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiFq2wtyeF8O8pifUsxgLPYIRiDzftJQiTuP_jNw2ql8jYKgrOL-gU-Dv63oMHePVWbcjusjfC6XXdJFer6TWjWfFCJzuiIudALA7Nxr11dcB1d3EGOLHo8d-3KueV0YdY_MgGfG6PrlkVCVp19Z7d2GWwvnrntCkVKi6TEJTsZ2fKIDs4DDnoVliJEOA/s600/all.jpg"/></a></div><br><br>  
  
<a name="chapter3" style="font-size: 1.5em; text-decoration: none;"><b>3) Challenges in designing a new sk6812/ws2812b system</b></a><br /><br />
  
Unfortunately, a certain disadvantage of Neopixel type LEDs like sk6812 is a rather slow data bus ~800KHz. This is especially true for RGBW LEDs because we need to send as much as 4 bytes of data for each LED and only 3 bytes in case of RGB ws2812b. This limits the maximum refresh rate. However, the latest versions of HyperSerialESP32 and HyperSPI offer HyperHDR a solution to this problem without compromising quality.<br /><br />

Since we can't increase the speed of the data bus, we have to work around this problem in a different way: split a long single LED strip into two smaller ones. In this way, each of them will have a separate data bus and will be able to be refreshed at twice as often as the original single and long LED strip. So far, the problem remained how to easily offer the configuration of such a solution and ensure perfect synchronization between both smaller segments? After all, we don't want both segments to render even slightly out of sync scenes or make the construction or configuration of such a system so complicated, that it will surpass the abilities of an average mortal.<br /><br />

<a name="chapter4" style="font-size: 1.5em; text-decoration: none;"><b>4) Proposed solution: parallel multi-segment</b></a><br /><br />  
  
This is where the latest HyperSerialESP32 v9 and HyperSPI v9 come to the rescue with the true parallel multi-segment output. Just choose the solution that suits you better. Parallel multi-segment mode is currently supported only by ESP32 and ESP32-S2 (mini lolin). Unfortunately, today the Esp8266 is too limited to offer similar solution. Parallel multi-segment output means that the signal for both segments is sent at exactly the same time using ESP parallel I2S interface, so both segments are perfectly synchronized.<br /><br />

Parallel multi-segment not to be confused with WLED segments: it's a completely different solution that can't provide the same experience at all in terms of quality (DMA pre-fill mode to ensure smooth rendering) and synchronization of segments.<br /><br />
  
<a name="chapter5" style="font-size: 1.5em; text-decoration: none;"><b>5) Things to consider for single or multi-segment</b></a><br /><br />
  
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

<a name="chapter6" style="font-size: 1.5em; text-decoration: none;"><b>6) Single-segment scheme for new LED system</b></a><br /><br />  
  Many thanks for <a href="https://github.com/pavel-ponomarev">@pavel-ponomarev</a> for help with the diagrams. Connections between Rpi pinout and ESP pinout are needed only if you use HyperSPI. For HyperSerialESP32 only full USB connection between ESP and Rpi is neccesery.<br><br>

<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEglZwPUxmp0INSnMRpT0VLdCbmPrIFdAgoveADiBnUCZ39S8wz1m1CH9OVgL1oTIgT8haXcinDrjuLlb6gvMafV4sIk2b-8fPCTx1bz6Wgx2rENnVSW7lv3S3C5qWYaLO7cBhiH4jcYur73oT0T9q2774OMoimY9slYGCwDl3Z_xFdqjb5Z9WNaGHiPKQ/s6521/single_segment.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="600" data-original-height="2305" data-original-width="6521" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEglZwPUxmp0INSnMRpT0VLdCbmPrIFdAgoveADiBnUCZ39S8wz1m1CH9OVgL1oTIgT8haXcinDrjuLlb6gvMafV4sIk2b-8fPCTx1bz6Wgx2rENnVSW7lv3S3C5qWYaLO7cBhiH4jcYur73oT0T9q2774OMoimY9slYGCwDl3Z_xFdqjb5Z9WNaGHiPKQ/s600/single_segment.png"/></a></div><br>
The above Fritzing sketch is available <a href="https://disk.yandex.com/d/xpOkXHE68ZZabQ">here for download.</a><br><br>
  
You only need the already built firmware from the HyperSerialESP32/HyperSPI <i>Releases</i> section. Upload it to the ESP device and configure it according to the instructions you will find on the project homepages. For general HyperHDR setup instructions, see the <a href="https://github.com/awawa-dev/HyperHDR/wiki/Quick-start">HyperHDR wiki</a>. Then skip to <a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter9">"Optimizing HyperSerialESP32/HyperSPI chapter"</a>.<br /><br />
  
<a name="chapter7" style="font-size: 1.5em; text-decoration: none;"><b>7) Multi-segment scheme for new or upgraded LED system</b></a><br /><br />  

Upgrading your current setup to parallel multi-segment: depending on how it's built, you'll need to carefully physically separate the data lines in the middle of the LED strip to get two equal smaller segments. You don't need to break the existing +5V and ground lines, although it may give you more room to firmly attach the new data line. Connect a new data line cable at the beginning of the segment that no longer has a data input. After soldering, secure it mechanically permanently using e.g. hot glue. Make sure it is not touching/shorting adjacent ground or +5V lines. You don't use the SECOND_SEGMENT_REVERSED option described later when compiling your firmware for ESP driver. Remember that both data lines from the ESP/level-shifter to the LED strip should be fairly even and short.<br /><br />

<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh1uF6hePLRCnXx-adhXWYtRoZrQYXzCPjUiA-5jLdUB21U_ejsqNoFeL52BSvCXxZX_HFcZsU8K4OGmEATm5xg5RSq_UkPHxVuSGYg-dtIS3-ye57_buu59khqkm9fjR9-BK3DEnpW9twKbe9272JhaNyk6v5o2Yz-hxHe-qhqUA_olV9B2lA3CkkvxA/s4056/multi_upgrade.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="600" data-original-height="1828" data-original-width="4056" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh1uF6hePLRCnXx-adhXWYtRoZrQYXzCPjUiA-5jLdUB21U_ejsqNoFeL52BSvCXxZX_HFcZsU8K4OGmEATm5xg5RSq_UkPHxVuSGYg-dtIS3-ye57_buu59khqkm9fjR9-BK3DEnpW9twKbe9272JhaNyk6v5o2Yz-hxHe-qhqUA_olV9B2lA3CkkvxA/s600/multi_upgrade.png"/></a></div><br>
The above Fritzing sketch is available <a href="https://disk.yandex.com/d/WCqD77zB6SUs_g">here for download.</a><br><br>  

The construction of the new system is much simpler: from the LED strips you build two segments facing in opposite directions. The data lines cannot connect between them. One picture will replace many words (thank you <a href="https://github.com/awawa-dev/HyperSPI/discussions/12#discussioncomment-4874339">@pavel-ponomarev</a>).<br /><br />
  
<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgd2jR6f-x94D93tZlu6pNYr74bZ4jtOm7YbN0mV0Z4o1toj7lw6EWPytgjWeQJXhIK4ebDs5jXbJjKepslWw48MQpcHuBESU47vz3pYb5DsF-2-t-Ms2PR4gP4QowFpWGgfN1P6TQXOcdUL97jVKJrk872R3-5u_ik-nnSkjoElua4MT-dutB_JfbHTQ/s2100/Clipboard04.jpg" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" width="600" data-original-height="2025" data-original-width="2100" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgd2jR6f-x94D93tZlu6pNYr74bZ4jtOm7YbN0mV0Z4o1toj7lw6EWPytgjWeQJXhIK4ebDs5jXbJjKepslWw48MQpcHuBESU47vz3pYb5DsF-2-t-Ms2PR4gP4QowFpWGgfN1P6TQXOcdUL97jVKJrk872R3-5u_ik-nnSkjoElua4MT-dutB_JfbHTQ/s600/Clipboard04.jpg"/></a></div><br><br>

<a name="chapter8" style="font-size: 1.5em; text-decoration: none;"><b>8) Multi-segment HyperSerialESP32/HyperSPI firmware and HyperHDR configuration</b></a><br /><br>
For multi-segment we need to compile our own HyperSerialESP32/hyperSPI firmware to take into account where the second segment starts and whether it is reversed (new setup) or not (upgrade of the old single to multi-segment). But don't worry: you don't need to install any application on your computer or have any programming skills to do it. The whole process takes only a few minutes and is completely online. All you need is a free Github account.<br><br>
  Follow the manual available <a href="https://github.com/awawa-dev/HyperSerialESP32/wiki">here</a> or <a href="https://github.com/awawa-dev/HyperSPI/wiki">here</a> and stop at step 5.<br><br>
For HyperSerialESP32 now we can increase in <i>platformio.ini</i> configuration file the default serial port speed: for ESP32 MH-ET Live (CH9102x) set <code style="background-color:LightGray;">&nbsp;4000000&nbsp;</code> and for ESP32-S2 Lolin mini set <code  style="background-color:LightGray;">&nbsp;5000000&nbsp;</code>. <font color="red">Remember than you need to use this new speed also in the HyperHDR Adalight driver instead of the default <code style="background-color:LightGray;">&nbsp;2000000&nbsp;</code> speed</font>.<br><br>
  <div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8H6QmuF5y5tLScRrbLlpN8MQyNKBWBklm-w5EIDHBSWyjupfSa5IP803jdXzVP9E8Sb7dKgfB5F3sKHuGkyk5YYtBrcRQNrh4Ia7Xc7TM5frHz7tSpKKUrRXDRzIF6rGLCFTG8OMb5TQ8Kz6kZpUpQvc4Ffsenlekrq6Ek0M75X_qMBpNllWhGXvNww/s1600/speed.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="188" data-original-width="900" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8H6QmuF5y5tLScRrbLlpN8MQyNKBWBklm-w5EIDHBSWyjupfSa5IP803jdXzVP9E8Sb7dKgfB5F3sKHuGkyk5YYtBrcRQNrh4Ia7Xc7TM5frHz7tSpKKUrRXDRzIF6rGLCFTG8OMb5TQ8Kz6kZpUpQvc4Ffsenlekrq6Ek0M75X_qMBpNllWhGXvNww/s1600/speed.png"/></a></div><br><br>
  
There are 3 options (append <code style="background-color:LightGray;">-D</code> prefix) when defining the second segment in HyperSerialESP32 and HyperSPI :<br>
<ul>  
  <li><code style="background-color:LightGray;">&nbsp;SECOND_SEGMENT_START_INDEX&nbsp;</code> start of the second segment, total number of LEDs in the first segment</li>
  <li><code style="background-color:LightGray;">&nbsp;SECOND_SEGMENT_DATA_PIN&nbsp;</code> this is the GPIO data pin for your second stripe. Recommend to use GPIO4.</li>
  <li><code style="background-color:LightGray;">&nbsp;SECOND_SEGMENT_REVERSED&nbsp;</code> if present, the second segment is reversed relative to the first one (new setup). We do not use this option if both segments have the same direction (upgrade of the old single-segment setup)</li>
</ul><br>
We find in the edited file sections suitable for our ESP (ESP32 and ESP32-S2 have separate sections) and the type of LEDs and define the second segment there.<br><br>For example, I have an SK6812 RGBW Cold White segment of 340 LEDs split into two 170 segments in opposite directions (new setup). I'm using ESP32 and HyperSerialESP32 and the LED output for the second segment is GPIO4.My setup would look like this: locate <code style="background-color:LightGray;">[env:SK6812_RGBW_COLD]</code> section for ESP32 and SK6812 RGBW Cold white. Append to build_flags my configuration:<br>
<code style="background-color:LightGray;font-size: 0.68em;">build_flags = ... ${env.build_flags} <span style="background-color:LightGreen;">-DSECOND_SEGMENT_START_INDEX=170 -DSECOND_SEGMENT_DATA_PIN=4 -DSECOND_SEGMENT_REVERSED</span></code><br>

<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiicKWoCY2QDn_Ll669nE94Pi8CWJUIgoisZsa2WtH9A2UAOASNFFZNDaDOwq3szIZdswlBT81J2k7ETraJcerDy8kXSt9wMM96UN7UONJ_XfvuVOuiSb2CfvBBUw8H9oKJQjaqksW1MZtIN77oMFBHpqqUZ8HOGeHg6v58iEgXMMWGMTmHHY6X-wWFrg/s1600/sk.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="123" data-original-width="1024" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiicKWoCY2QDn_Ll669nE94Pi8CWJUIgoisZsa2WtH9A2UAOASNFFZNDaDOwq3szIZdswlBT81J2k7ETraJcerDy8kXSt9wMM96UN7UONJ_XfvuVOuiSb2CfvBBUw8H9oKJQjaqksW1MZtIN77oMFBHpqqUZ8HOGeHg6v58iEgXMMWGMTmHHY6X-wWFrg/s1600/sk.png"/></a></div>  
  
<br><br>  
Another example, I have an WS2812B RGB segment of 500 LEDs split into two 250 segments in same direction (upgraded setup). I'm using ESP32-S2 mini and HyperSerialESP32 and the LED output for the second segment is GPIO4. My setup would look like this: locate <code style="background-color:LightGray;">[env:s2_mini_WS281x_RGB]</code> section for ESP32-S2 and WS2812B. Append to build_flags my configuration:<br>
<code style="background-color:LightGray;font-size: 0.8em;">build_flags = ... ${env.build_flags} <span style="background-color:LightGreen;">-DSECOND_SEGMENT_START_INDEX=250 -DSECOND_SEGMENT_DATA_PIN=4</span></code><br>
<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgYGvSqIgJ5g-8LYuiQVI3440ON8jHbhSdoSIH8S6Y3wUIcfNQYJbjSxTnv2QR7RBYt_HfvTrC9g4DW_NUAxkXDyPA5qG084uUEUM8fghQNqEn_khcto17wh06zWIeqMT-kVdVkKh21DjV_kzlUeKJrXKWNRzMa2KPZu24rLC0KGBrTxaqAxhs83VNxFw/s1600/ws.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="158" data-original-width="900" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgYGvSqIgJ5g-8LYuiQVI3440ON8jHbhSdoSIH8S6Y3wUIcfNQYJbjSxTnv2QR7RBYt_HfvTrC9g4DW_NUAxkXDyPA5qG084uUEUM8fghQNqEn_khcto17wh06zWIeqMT-kVdVkKh21DjV_kzlUeKJrXKWNRzMa2KPZu24rLC0KGBrTxaqAxhs83VNxFw/s1600/ws.png"/></a></div>  <br><br>
Now you can commit changes to <i>platformio.ini</i> with the button at the bottom and wait a moment for Github Action to compile them, which is described in the next steps on the wiki. Download from Github Action the <i>zip</i> firmware package, unpack it and find the version you configured. Then follow the instructions on HyperSerialESP32 and HyperSPI to flash this firmware.<br><br>
  
Multi-segment in HyperHDR should be configured as one continuous segment. Everything is done in the HyperSerialESP32/HyperSPI software transparently and does not affect the configuration of the LED strip in HyperHDR which treats it in the same way as a single-segment. For example, if you have a multi-segment divided into two 250 LEDs segments you should configure it in HyperHDR as standard single LED strip of 500 LEDs. Check the <a href="https://github.com/awawa-dev/HyperHDR/wiki/Quick-start">HyperHDR wiki</a> for more details.<br><br>
  
<a name="chapter9" style="font-size: 1.5em; text-decoration: none;"><b>9) <font color="red">&nbsp;Important!</font> Optimization of HyperSerialESP32/HyperSPI settings in HyperHDR</b></a><br /><br>
We cannot force the Neopixel sk6812/ws2812b LED strip to render more frames than its internal data line can handle. Therefore, to avoid dropped frames or their buffering, which can sometimes introduce a slight lag, you should set the maximum refresh in smoothing so that the LED strip is able to render.<br><br>
To do so, follow the instructions at <a href="https://github.com/awawa-dev/HyperSerialESP32#usage-in-hyperhdr">HyperSerialESP32</a> or at <a href="https://github.com/awawa-dev/HyperSPI#performance-output">HyperSPI</a>. <font color="red">Remember that you need to set color as an effect, not an animation like "Rainbow swirl" because they have predefined settings that you cannot change</font>. For HyperSerialESP32 you also need to have an 'Esp8266/ESP32 handshake' option enabled in HyperHDR Adalight driver.<br><br>
  
I will show on the example of HyperSerialESP32 how to do it. I have defined a single segment of 400 RGBW LEDs in HyperHDR. I enabled the 'Continues output' option in <i>Smoothing</i> configuration and run the color as an active effect according to the manual mentioned earlier. From the benchmarks in the table that can be found in <a href="https://www.hyperhdr.eu/2023/02/ultimate-guide-on-how-to-build-led.html#chapter5">this section</a>, I know that the expected maximum refresh rate is between 83Hz and 42Hz. So I set it now to the highest value for testing: 83Hz.<br><br>

<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEilHg9jk3OWOxt3IP3JrwPwpK3J1-_LWKDceTpbWmVkhH-mYbt-RFNhS-cMRZfW3ZntrgSrMtpQlVnRW1Ec8OAfcMZoQmsjs4sZ2mlCuOzN3Xr9CT18St0RQGE0HxTZWTufXlI6aVCDRkzuI02Ss1uFOffUSSvonwXI83SwsJmmFm2trYg677o5RFO62Q/s1600/test1.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="458" data-original-width="800" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEilHg9jk3OWOxt3IP3JrwPwpK3J1-_LWKDceTpbWmVkhH-mYbt-RFNhS-cMRZfW3ZntrgSrMtpQlVnRW1Ec8OAfcMZoQmsjs4sZ2mlCuOzN3Xr9CT18St0RQGE0HxTZWTufXlI6aVCDRkzuI02Ss1uFOffUSSvonwXI83SwsJmmFm2trYg677o5RFO62Q/s1600/test1.png"/></a></div><br><br>  
  
After a few seconds, I stop the LED device in the Remote section and find the actual refresh rate in the logs. The test should be carried out several times (enable and disable the LED strip again) to eliminate possible interference.<br><br>

<div class="separator" style="clear: both;"><a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg75usL25qVEVp7btvkpleJOUXBc1ef4YwrDOWKP9KFM8DbyRcfIiiUFZjcSzQQXChTzyU_Kq8QnKXSncRXlLQCgXPoAcA1cvvfRfoFAtUvjPiYqfPQJ2kUEK7ddhgFxTu38lLl8u6dgIo6TVh687Ig2UJ7TcxqeIFMJXHvrNtTFRjaXbtlvG2m9DvHpg/s1600/test2.png" style="display: block; padding: 1em 0; text-align: center; "><img alt="" border="0" data-original-height="256" data-original-width="900" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg75usL25qVEVp7btvkpleJOUXBc1ef4YwrDOWKP9KFM8DbyRcfIiiUFZjcSzQQXChTzyU_Kq8QnKXSncRXlLQCgXPoAcA1cvvfRfoFAtUvjPiYqfPQJ2kUEK7ddhgFxTu38lLl8u6dgIo6TVh687Ig2UJ7TcxqeIFMJXHvrNtTFRjaXbtlvG2m9DvHpg/s1600/test2.png"/></a></div><br><br>  
  
So I know that my LEDs can be refreshed with a maximum of 62Hz. If the value is greater than 100 for smaller configurations, it usually doesn't make sense to set it so high. I go back to the <i>Smoothing</i> settings and set the refresh according to the result. Then I disable the 'Continues output' option. That's it. The same procedure applies to a multi-segment setup, although of course you can expect a higher refresh rate.<br><br>

</font>