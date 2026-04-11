> [!WARNING]
> The guide has been updated for incoming HyperHDR v22 version.

## Windows

- Download HyperHDR installer for Windows from HyperHDR github project.  
For example: `HyperHDR-22.0.0-Windows-AMD64.exe`

- Uninstall previous version of HyperHDR (if applied). 

- Run the installer. Windows probably will ask are you sure? It's default behavior for the first time usage for files downloaded from the internet without EV certificate which costs a lot.  
![obraz](https://user-images.githubusercontent.com/69086569/200921434-d279a3be-4fa5-4abb-8480-d642c53212b3.png)

- Then proceed with the installer... just click few times 'next' and 'finish'. 

- Run the HyperHDR from the desktop shortcut.

- The HyperHDR icon will show up in the right-bottom corner


- Click it the right button. The menu will show up. Then select 'Settings'. The browser will open HyperHDR www panel.

---

## Debian and Ubuntu (APT repository)

For the latest versions of Debian and Ubuntu, you can use our APT repository to install or update HyperHDR. The repository is located at [https://awawa-dev.github.io](https://awawa-dev.github.io/)

For very old Raspberry Pi platforms based on the ARMv6 architecture, like the Raspberry Pi Zero (not to be confused with the Raspberry Pi Zero 2 W), the latest installers we build and deliver are for the Debian Bookworm-based version. However, if you're on a newer system, you can build them yourself from source or try installing the Bookworm version.

1) **Installing**<br><br>
    All HyperHDR SD images since version v19beta2 are linked to the HyperHDR repository so you don't need this step if you use it.<br><br>
    If you have HyperHDR manually installed from Github or are using old SD images before v19beta2, remove HyperHDR first:<br>
    ```bash
    sudo apt remove hyperhdr
    ```
    Add HyperHDR repository and install the application:<br>
    ```bash
    type -p curl >/dev/null || sudo apt install curl -y
    curl -fsSL https://awawa-dev.github.io/hyperhdr.public.apt.gpg.key | sudo dd of=/usr/share/keyrings/hyperhdr.public.apt.gpg.key \
    && sudo chmod go+r /usr/share/keyrings/hyperhdr.public.apt.gpg.key \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hyperhdr.public.apt.gpg.key] https://awawa-dev.github.io $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hyperhdr.list > /dev/null \
    && sudo apt update \
    && sudo apt install hyperhdr -y
    ```  

2) **Upgrade**<br><br>
    If you already have a HyperHDR repository set up, you can easily update HyperHDR later:  
    ```bash
    sudo apt update && sudo apt install hyperhdr -y
    ```

---

## HyperHDR custom Raspberry Pi OS Distribution

Our SD image includes pre-installed HyperHDR with P010 Kernel Fix. The system image is built in the [https://github.com/awawa-dev/P010_for_V4L2](https://github.com/awawa-dev/P010_for_V4L2) repository thanks to Github Action and Raspberry Pi OS base image. We only support the 64-bit architecture, which allows our application to achieve its maximum performance.

- Download and extract the SD image from HyperHDR Github release repository. 7-zip is recommended.  

- Download Rufus: [link](https://github.com/pbatard/rufus/releases/latest). We do not recommend using the Raspberry Pi Imager for this installation, as it may interfere with certain settings, including the HyperHDR startup service.

- Insert prepared SD to the reader. Check the reader's letter assigned in Windows.  
  <br/><img width="348" height="405" alt="obraz" src="https://github.com/user-attachments/assets/51eb38f6-2e60-40f6-b1e3-9375da2bcb02" /><br/>
  <ol type="1">
    <li>Select the img file that you extracted from the downloaded archive</li>
    <li>Verify that the program selected correct SD card drive's letter</li>
    <li>Click 'Start' to begin the process of writing</li>
  </ol>
- After the image is written successfully probably you want to configure the Wifi connection for Raspberry Pi.

- Debian Trixie expects Wi-Fi configuration to be in a file named `wifi.nmconnection` located on the SD card (drive named `bootfs`). Open this file and edit its contents. For example:
  ```
  # Uncomment everything below this line and set your ssid and password
  [connection]
  id=wifi
  uuid=f81d4fae-7dec-11d0-a765-00a0c91e6bf6
  type=wifi
  interface-name=wlan0

  [wifi]
  mode=infrastructure
  ssid=NAME_OF_YOUR_WIFI

  [wifi-security]
  auth-alg=open
  key-mgmt=wpa-psk
  psk=WIFI_PASSWORD

  [ipv4]
  method=auto

  [ipv6]
  addr-gen-mode=default
  method=auto

  [proxy]
  ```

- Take the SD out of the card reader and put it into the Raspberry Pi.
  
After boot default host name is: **hyperhdr**  
Connect to the www panel using port 8090 (HTTP) or 8092 (HTTPS).  
Default user is: `pi`  
Default password is: `raspberry`  
For security reasons, you may consider changing the password for *pi* user after the first boot. ⚠️  
SSH and SPI are enabled on default.  

---

## Linux Debian/RPM/ArchLinux

- Connect to your Linux OS using SSH client (putty) or using keyboard/monitor. Log in with your default user.  

- First uninstall the previous version of HyperHDR (if applied). For ex. for Debian/Ubuntu:  ````sudo apt remove hyperhdr````

- Go to the tmp directory:  ````cd /tmp````

- Download the package from HyperHDR Github release section to the current ```tmp``` directory.
    - Raspberry Pi OS 32bits choose ````armhf```` suffix. For example:  
      ````wget https://github.com/awawa-dev/HyperHDR/releases/download/v22.0.0/HyperHDR-22.0.0-Linux-armhf.deb````

    - Raspberry Pi OS 64bits choose ````aarch64```` suffix. For example:  
      ````wget https://github.com/awawa-dev/HyperHDR/releases/download/v22.0.0/HyperHDR-22.0.0-Linux-aarch64.deb````

    - Generic x86 Debian/Ubuntu Linux: choose ````amd64```` suffix. For example:  
      ````wget https://github.com/awawa-dev/HyperHDR/releases/download/v22.0.0/HyperHDR-22.0.0-Linux-amd64.deb````

    - RPM based system choose ````RPM```` extension. For example:
      ````wget https://github.com/awawa-dev/HyperHDR/releases/download/v22.0.0/HyperHDR-22.0.0.43.beta1-x86_64.rpm````

    - Arch Linux based system choose ````pkg.tar.zst```` extension. For example:
      ````wget https://github.com/awawa-dev/HyperHDR/releases/download/v22.0.0/HyperHDR-22.0.0beta1-1-x86_64.pkg.tar.zst````
  
- Install the package that you have downloaded from the current directory. For example:    
    - Generic Debian/Ubuntu Linux for ex.: ````sudo apt install ./HyperHDR-22.0.0-Linux-aarch64.deb````

    - RPM based system for ex.: ````sudo dnf install ./HyperHDR-22.0.0.43.beta1-x86_64.rpm````

    - Arch Linux based system for ex.: ````sudo pacman -U ./HyperHDR-22.0.0beta1-1-x86_64.pkg.tar.zst````

- HyperHDR service is only installed when no GUI is detected. This is because system services cannot access software screen grabbers (such as Pipewire) when a graphical session is active. However, you can run HyperHDR from the menu or install the service manually if you don't care about software grabbers (replace `pi` with your user name):  
````sudo systemctl enable --now hyperhdr@pi.service````

- If the service is active or you ran the application manually, HyperHDR should be up and running on the 8090 (HTTP) or 8092 (HTTPS) port.

- If the WWW panel is out of reach then run the following command to check what's happening: ````/usr/bin/hyperhdr -d````  

- To start/stop HyperHDR service on Raspberry Pi execute: ````sudo systemctl start/stop hyperhdr@pi.service````
  
---

## macOS

HyperHDR provides a very user-friendly native DMG installation container for both Intel and arm64 (M1–M4) platforms.  

- Download and mount the DMG container. The setup installation process will start, and you will be prompted to install the application on your system. To do that, drag the HyperHDR icon to your Applications folder.
  
![Screen Shot 2022-08-21 at 6 37 49 PM](https://user-images.githubusercontent.com/69086569/185809648-211c406a-9c4e-49bb-ab6b-13040d456059.png)

- HyperHDR should then be available in your Finder's Applications folder. Launch it. After the application starts, macOS will ask you to grant camera permission for HyperHDR. This is required. If you missed the request, you can always change your choice later in macOS System Settings. A similar dialog for granting microphone permission will appear when you use the sound effects or the system software screen grabber for the first time (an application restart is required in this case).

- While HyperHDR is running, it displays an icon ('H') in the upper-right corner. You can use it to open the menu, which contains the 'Settings' option that allows you to open the browser with the HyperHDR configuration panel.

  ![image](https://user-images.githubusercontent.com/69086569/133222218-b43ba544-fe54-4983-a504-780b5cd7bb6d.png)

- Now it's time to go through the typical HyperHDR configuration process.  

  ![Screen Shot 2021-09-12 at 3 39 33 PM](https://user-images.githubusercontent.com/69086569/133223966-8f271a2c-6720-4a6a-8446-942489b95e71.jpg)

