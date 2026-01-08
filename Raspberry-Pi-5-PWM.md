The Raspberry Pi 5 can use its RP1/PIO controller to control Neopixel LEDs, such as WS212B RGB or SK6812 RGBW, using GPIO.  
You should still use a 3.3V to 5V level shifter to be fully compliant with the specifications of these LEDs.

1 Requires root! Works only for Raspberry Pi 5 or newer if equipped with RP1 controller.
2 Must define LED strip in the overlay first! 
- For example: `echo "dtoverlay=ws2812-pio,gpio=18,num_leds=30,rgbw" | sudo tee -a /boot/firmware/config.txt` 
or edit `/boot/firmware/config.txt` manually
- Adjust `num_leds`: total number of LEDs, must be configured the same in HyperHDR
- Adjust  `rgbw` only for sk6812 RGBW, otherwise remove it
- After editing /boot/firmware/config.txt restart is required
- If you configure everything correctly, you should see the /dev/leds0 device in dmesg log
<img width="400" height="42" alt="obraz" src="https://github.com/user-attachments/assets/33f43c9b-28a3-4bd3-aea3-3de708dda52b" />

> [!WARNING]
> Requires fixed ws2812 PIO kernel module: https://github.com/raspberrypi/linux/issues/7108 
> As for 2025-10-29 you need to switch Trixie kernel to testing kernel version and reboot:
> `sudo rpi-update beb2783757e6aa6c4abe4187dc74da4ce2f451fc`
> It will be included in the next RPi OS release for kernel > 6.12.55

--- 

Testing setup: <br/>

<table>
<tr>
<td>
  <br/>
</td>
<td >
<img width="400" height="200" alt="obraz" src="https://github.com/user-attachments/assets/670bbe27-1f80-4453-a91d-77f6eed929ea" /> <br/>
</td>
</tr>
<tr>
<td>
<img width="400" height="400" alt="obraz" src="https://github.com/user-attachments/assets/e3ca0c96-ac9f-4f4a-b047-077b2f930f72" />
</td>
<td>
<img width="400" height="400" alt="obraz" src="https://github.com/user-attachments/assets/7620f036-d4f6-40f9-853a-5a60fee08fed" />
</td>
</tr>
</table>

---

Results of testing using fixed kernel module: <br/>
<img width="800" height="492" alt="obraz" src="https://github.com/user-attachments/assets/5e66cd6b-71bd-4cbf-b0d4-c944a370b870" />
<img width="800" height="504" alt="obraz" src="https://github.com/user-attachments/assets/ec420574-7d10-45f3-b4cf-fcc499a13eac" />
<img width="800" height="493" alt="obraz" src="https://github.com/user-attachments/assets/11aa3f36-02b4-4098-bc19-676a334b2ffb" />


