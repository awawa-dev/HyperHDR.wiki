![Screen Shot 2021-09-12 at 3 51 32 PM](https://user-images.githubusercontent.com/69086569/133064495-eab45ca5-f23e-4b7d-803b-fcc6e1b54e36.jpg)
![Screen Shot 2021-09-12 at 3 51 32 PM](https://user-images.githubusercontent.com/69086569/133064543-94a381b7-bbe7-46c1-8ef4-a27b077e978e.jpg)
## Introduction
  
In the tutorial, I will configure two instances of light sources: a classic LED strip on the back of the TV (highspeed AWA adalight USB) and a remote instance of Philips Hue lamps. Both will be used at the same time to get a deeper immersion in the ambient lighting. Of course, you can only use one instance with LED strip and skip the part for the second instance. HyperHDR is installed on Apple macOS. But the steps are pretty much the same for other operating systems as the LED drivers used are independent of the operating system. The Ezcap 321 USB grabber serves as a video source.
  
Ok let's get started. Connect to HyperHDR using the address:
````http://IP_OF_HYPERHDR:8090````

![Screen Shot 2021-09-12 at 3 25 16 PM](https://user-images.githubusercontent.com/69086569/133034578-1449c0f9-90ae-4b46-93f0-b25e3ee489f4.jpg)
  
Main menu is located on the left part of the page:

![menu](https://user-images.githubusercontent.com/69086569/133036282-ef70e8f8-1810-414c-a23d-ef02ee3a043e.jpg)

The instance switch button is disabled for now because there is only one instance at the beginning. There is a warning about setting a new password, so it's a good idea to do it now. Go to the "Advanced" section:
  
  ![newPassword](https://user-images.githubusercontent.com/69086569/133037446-68fc8b99-b30e-489d-85a9-ff8818444cd0.jpg)
  
## Configuring the LED strip

First give a friendly name for our instance:  

![Screen Shot 2021-09-12 at 3 25 52 PM](https://user-images.githubusercontent.com/69086569/133042711-e3624f33-f240-4c8c-a4fe-e61c063b674d.jpg)

  
  The LED strip is controlled by USB high-speed HyperSerialWLED/HyperSerial8266/HyperSerialESP32. So go to the LED devices and select 'LED hardware' tab then adalight from the list.

![Screen Shot 2021-09-12 at 3 26 33 PM](https://user-images.githubusercontent.com/69086569/133044149-7208189a-b2f9-4c74-b0de-7ce95edeae9c.jpg)

  On Raspberry Pi the COM list could be different. Remember that Rpi 3 & 4 has available Bluetooth device that is enabled on default.
  
  ![adalight](https://user-images.githubusercontent.com/69086569/133046533-d46c71b3-2c09-4e8a-a328-2abc903c5565.jpg)

  Because we use non-standard highspeed AWA protocol @2Mb we need to configure two more things:  

![Screen Shot 2021-09-12 at 3 26 55 PM](https://user-images.githubusercontent.com/69086569/133044960-a5a8ad1c-378e-4644-8c4c-6d3e517f7f34.jpg)

  Now we need to set geometry of the LED strip. For example let's assume we have: input in the middle of the bottom, 50 LEDs at the top, 25 LEDs on the left/right.
 At the bottom we 40 LEDs and a gap of 10 LEDs so you must put 50 LEDs (40 + 10) as bottom and set gap as 10. 

![Screen Shot 2021-09-12 at 3 30 12 PM](https://user-images.githubusercontent.com/69086569/133050660-29d02ee0-2dd2-454e-b218-4903d1811aa0.jpg)

Still there is a problem with the input position. Set gap & input position to 95 (top 50 + right 25 + one of bottom part 20)

![Screen Shot 2021-09-12 at 3 30 55 PM](https://user-images.githubusercontent.com/69086569/133050079-9a3d73f6-13ab-479f-9295-ef22e7be4103.jpg)

## Second instance with Philips Hue
  
  First create new instance for our Philips Hue lamp:  
  
![Screen Shot 2021-09-12 at 3 50 33 PM](https://user-images.githubusercontent.com/69086569/133062949-34d4352a-eea6-41be-a038-9729b5eb9e06.jpg)

  Now switch to the new instance:  
  
![Screen Shot 2021-09-12 at 3 50 47 PM](https://user-images.githubusercontent.com/69086569/133063131-f1cbd4f0-a961-4021-80a0-e5990b6704a6.jpg)

  Then add Philips Hue light source and run the wizard:  
  
![Screen Shot 2021-09-12 at 3 51 14 PM](https://user-images.githubusercontent.com/69086569/133063351-521aa65c-1167-4881-8b8a-d8695194d2ca.jpg)

  The wizard should find the Philips Hue bridge in the same subnetwork:  
  
![Screen Shot 2021-09-12 at 3 51 26 PM](https://user-images.githubusercontent.com/69086569/133063546-6189bb04-7710-4b22-853a-68fe67cd4f33.jpg)

![Screen Shot 2021-09-12 at 3 51 32 PM](https://user-images.githubusercontent.com/69086569/133064575-f7842a34-b5ef-4853-83ee-de6aa339cd53.jpg)

![Screen Shot 2021-09-12 at 3 52 37 PM](https://user-images.githubusercontent.com/69086569/133064632-912c7d59-83ac-4cd9-8af7-a64ac835bf53.jpg)


![Screen Shot 2021-09-12 at 3 52 58 PM](https://user-images.githubusercontent.com/69086569/133064711-bd3f2f4a-7a3b-41be-8fb9-afcd67deb5b5.jpg)
![Screen Shot 2021-09-12 at 3 53 07 PM](https://user-images.githubusercontent.com/69086569/133064713-4a1f9071-5d95-4e01-9c5e-1c1335e357bf.jpg)
