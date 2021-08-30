Welcome to the HyperHDR wiki!

Before you begin..things that you should have:
- LED strip or other supported light source like Philips Hue
- Power supply for the LED strip
- Modern video grabber
- Voltage (3.3V to 5V) level shifter, for example: SN74AHCT125N
- Common ground between your LED strip ground and LED driver (Raspberry Pi or ESP8266/ESP32)
- Unit running HyperHDR  
  
Because HyperHDR supports now most major systems and very fast external LED drivers exist (HyperSerial8266, HyperSerialESP32) classic choice with Raspberry Pi is not so obvious. Still, Raspberry Pi can be considered as fully independent solution which could driver SPI Led strip or use fastest external cable solution for generic Esp8266/ESP32: HyperSPI.  
  
For the LED strip I strongly recommend SK6812 RGBW. After some experiments my current, personal choice is SK6812 RGBW 'cold white' 96 LEDS/meter with 100W power supply. Mounted on the wooden frame at 45 angle towards the wall. 'Cold white' provides very balanced white channel, 'neutral white' is a bit yellow. It should be your personal choice. To use 96 LEDS/meter strip you must put it very close to the wall (up to ~8cm), otherwise colors start to blend and maybe a better choice could be 60 LEDS/meter. 

