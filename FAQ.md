Use linux 'top' command with per core view (press 1) or preferable 'htop'. On Rpi 2/3/4 max limit is 400% (4 cores per 100%). **The problem will occure when one of the core's usage is close to the 100% limit, not when overall usage is for example between 200-300% where each core if far from the individual limit.**

Check the performance statistics that are updated every minute in System➔Log page. 

Thanks to our colleague @mjoshd there is a HyperHDR integration plugin for Home Assistant. Check the details on the website of the project [https://github.com/mjoshd/hyperhdr-ha](https://github.com/mjoshd/hyperhdr-ha) Also you can test a HA plugin to install HyperHDR [link](https://github.com/ihrapsa/hassio-addons) (thanks @ihrapsa)   

We do not support driving WS281x and especially SK6812 LED strips directly from the Raspberry Pi although it's theoretically possible: [link](https://github.com/awawa-dev/HyperHDR/discussions/111). If you made it and it works, fine, but most of our users weren't so lucky. You should use external ESP8266/ESP32 (preferable with CH340G or CP2104 onboard) or better Pico/rp2040 with built-in or external 3.3V to 5V voltage level shifter.

Usage of WS281x/sk6812 LED strip with Rpi directly (PWM mode) requires _root_ privileges. Otherwise you may get _'Error message: mmap() failed'_ ([read more](https://github.com/awawa-dev/HyperHDR/issues/52)) :warning: **The PWM method does not work on Raspberry Pi 5 due to significant hardware changes!**

[Example of Docker installation](https://github.com/awawa-dev/HyperHDR/discussions/594#discussioncomment-6397109)

[How can i install HyperHDR under Libreelec?](https://github.com/awawa-dev/HyperHDR/wiki/LibreELEC)

[Android screen grabber?](https://github.com/awawa-dev/HyperHDR/discussions/824)

[Automatic HDR tone mapping switching for USB grabber using webos/piccap](https://github.com/awawa-dev/HyperHDR/discussions/532)

[What do these HyperHDR performance statistics mean?](https://github.com/awawa-dev/HyperHDR/wiki/Quick-start#how-to-read-hyperhdr-statistics)

[Alternative ARM platforms for Raspberry pi](https://github.com/awawa-dev/HyperHDR/discussions/454) But why not try Intel N100 SBC, which offers overwhelmingly higher performance than RPi and affordable Windows 10/11 in which even screen capture works very well using hardware acceleration and _stably_ (currently unachievable under Linux for quite a lot of configurations/distributions, unfortunately)

[Cannot open '/dev/video0' error code 13, Permission denied](https://github.com/awawa-dev/HyperHDR/discussions/555)