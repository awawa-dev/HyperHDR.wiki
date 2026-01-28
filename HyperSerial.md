Advanced configuration and diagnostic for ESP & Raspberry Pi Pico board with uploaded HyperSerialEsp8266, HyperSerialESP32 or HyperSerialPico (requires HyperHDR v20 or newer) firmware. 

> [!NOTE]
> Currently Raspberry Pi Pico boards are recommended. There are even LEDs-specialized models of Pico boards from Adafruit or Pimoroni equipped with a 3.3V to 5V level shifter, so you don't have to add anything or solder to them. They cost around 10-15$ depending on the model.

What is unique compared to the Esp8266/ESP32/ESP32-S2 boards, Pico thanks to the PIO I/O coprocessor is able to produce a very high quality and precise signal. Which is especially required for the Neopixel sk6812/ws8212b LED strips. The signal from the ESP boards is usually well tolerated by most variants of the Neopixel LED strip, but the emulation of their protocol brings with it various side effects, such as high memory consumption (limitation of the maximum length of the LED strips), slightly drifting I2S data clock (still within LEDs tolerance), IRQ thunderstorm when RMT is used, etc. My tests of the Pico board together with practical measurements of signal timings allow us to conclude that this board is free of these drawbacks and still it is very cheap: ~$2 for the mini version (which is fully functional and works well) and $3-4 for the larger version with full GPIO connector.

Find out more here: 
- https://github.com/awawa-dev/HyperSerialESP32
- https://github.com/awawa-dev/HyperSerialEsp8266
- https://github.com/awawa-dev/HyperSerialPico

Esp8266/ESP32/rp2040 handshake option:  

![obraz](https://user-images.githubusercontent.com/69086569/205315134-baf62299-88d3-4cae-95b1-c968a052a7b9.png)

that allows:
- reset the ESP32/Esp8266 board at the beginning
- after the reset is performed, we read the initial HyperSerialEsp8266/HyperSerialESP32 boot message and check it
![obraz](https://user-images.githubusercontent.com/69086569/205317344-ce16d068-86c8-44c0-8c75-81eeef3d50ab.png)

- if the board is not capable of the 2Mb speed (or any other speed set in HyperHDR) the user will see a warning 
![obraz](https://user-images.githubusercontent.com/69086569/205162012-1de8fa07-9029-43a3-8a65-c5970f21fb4b.png)

- after the LED device is stopper, we read the statistics (just wait few seconds). Still we maintain one way communication at the same time, because of problems with the performance of duplex for certain system/drivers. 

![obraz](https://user-images.githubusercontent.com/69086569/205161035-e0be7b4a-683e-477f-905b-3030b2541f1f.png)

![obraz](https://user-images.githubusercontent.com/69086569/205160361-2a26d880-0e38-4d32-add0-bcc6c297adf9.png)

  
--------------------------------------------------------------------------------------------------------------  

If you have the 'Continuous output' option disabled, you may see dropped frames in the statistics (trash‑can icon). With this option off, HyperHDR saves resources by skipping RGB frame updates to the LED device more often than once per second if the frames are identical. Otherwise, these statistics may indicate that the LED rendering queue is becoming clogged:

![obraz](https://user-images.githubusercontent.com/69086569/205317630-78013485-1f92-45a8-8fbc-160bb8b5211b.png)


