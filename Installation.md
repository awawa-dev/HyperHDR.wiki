## Windows

- Download HyperHDR installer for Windows from HyperHDR github project. \
For example: ````HyperHDR-16.0.0.1-Windows-AMD64.exe````

- Uninstall previous version of HyperHDR (if applied). 

- Run the installer. Windows probably will ask are you sure? Yes, you are 😉 It's default behavior for the first time usage for files downloaded from the internet without EV certificate which costs a lot.


- Then proceed with the installer... just click few times 'next' and 'finish'. Congratulation, you've got your HyperHDR system installed :slightly_smiling_face:

- Run the HyperHDR from the desktop shortcut.

- The HyperHDR icon will show up in the right-bottom corner


- Click it the right button. The menu will show up. Then select 'Settings'. The browser will open HyperHDR www panel.

## RaspberryPi OS (SD card image installation)

- Download and extract the SD image from HyperHDR github release repository.

    - For Raspberry Pi Zero,1,2 choose: ````SD-card-image-rpi012-armv6.zip````

    - For Raspberry Pi 3 and 4 (32bit) choose: ````SD-card-image-rpi34-armv7.zip````

    - For Raspberry Pi 3 and 4 (faster, 64bit) choose: ````SD-card-image-rpi34-aarch64.zip````

- Download and install Win32 Disk Imager

- Insert prepared SD to the reader. Check the reader's letter assigned in Windows.

- Run Win32DiskImager

    - Verify that the program selected correct SD card drive's letter
    - Select the img file that you extracted from the downloaded archive.
    - Click 'Save' to begin the process of writing

- After the image is written successfully probably you want to configure the Wifi connection for Raspberry Pi.

- Create file named wpa_supplicant.conf in the boot folder on the SD card and edit its content.\
  For example (edit your network and password):

````
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=PL

network={
     ssid="Name of your wifi LAN"
     psk="Password for your wifi LAN"
}
````

- Take the SD out of the card reader and put it into the Raspberry Pi.
- It is recommended to reboot the system after first boot because the user (pi) is just created then and the service may be unavailable during that session.
  
After boot default host name is: **HyperHDR**  
Connect to the www panel using port 8090 (HTTP) or 8092 (HTTPS).  
Default user is: ````pi````  
Default password is: ````raspberry````  
SSH and SPI are enabled on default.  
  
## Linux

- First please get rid off of the previous version of HyperHDR (if applied):  \
````$sudo apt remove hyperhdr````

- Download the package from HyperHDR github release repo to the current directory.
    - Raspberry Pi Zero,1,2: choose ````v6l```` suffix.  \
      For example: ````HyperHDR-17.0.0.0-Linux-armv6l.deb````

    - Raspberry Pi 3 and 4 (32bits OS): choose ````v7l```` suffix.  \
      For example: ````HyperHDR-17.0.0.0-Linux-armv7l.deb````

    - Raspberry Pi 3 and 4 (faster, 64bits OS): choose ````aarch64```` suffix.  \
      For example: ````HyperHDR-17.0.0.0-Linux-aarch64.deb````

    - Generic x86 Linux: choose ````x86_64```` suffix.  \
      For example: ````HyperHDR-17.0.0.0-Linux-x86_64.deb````
  
- Install the package that you have downloaded from the current directory.  \
     For example:  \
````$sudo apt install ./HyperHDR-17.0.0.0-Linux-armv7l.deb````

- HyperHDR should be up and running on the 8090 (HTTP) or 8092 (HTTPS) port.

- If the WWW panel is out of reach then run the following command to check what's happening:  \
````$/usr/bin/hyperhdr -d````  

- To start/stop HyperHDR service on Raspberry Pi execute:  \
````$sudo systemctl start/stop hyperhdr@pi.service````
  
## macOS

Since version 16 HyperHDR offers direct support for USB grabbers for macOS (native x64 application, runs on Apple M1 in emulation also) and provides very friendly DMG installation container.

- Download and run DMG container. Setup installation process will start:

- After setup is finished you will have mounted volume with HyperHDR application. 

- Drag HyperHDR application from DMG container to your applications folder. Next run it.

- It will take some time (up to one minute) for a first run. HyperHDR icon will be "jumping" in the lower-right corner. Wait until it finishes:

- After the application starts macOS will ask you about granting camera permission for hyperhdr application. It's required. If you missed the request you can always redo your choice in the macOS' system options. Similar dialog about granting microphone permission shows up when you use the sound effect or system software screen grabber for the first time (the application restart is required here).  

- HyperHDR application is running now. Click HyperHDR icon ('H') in the upper-right corner to bring the menu and then click the settings item. It opens the browser with HyperHDR configuration panel.  

- Now it's time to go through the typical HyperHDR configuration process. Below you have a screenshot with HyperHDR running video capturing and communicating with the LED strip using HyperSerialWLED connected to the USB port.  
    - macOS Catalina:
    - macOS Big Sur: