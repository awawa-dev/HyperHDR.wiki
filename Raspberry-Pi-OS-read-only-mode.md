## Make your Raspberry Pi system read-only
  
Raspberry Pi OS system has a very nice tool that you can use to enable/disable the read-only mode at will.

````sudo raspi-config````
  
It will protect your Raspberry Pi system from corruption if you don't have a dedicated & safe powering off mechanism for the Rpi. And will extend the life of your SD card since all writes will be stored in the memory.

![obraz](https://user-images.githubusercontent.com/69086569/136694469-67455167-c148-4eb5-9b5d-67268110d1d8.png)
![obraz](https://user-images.githubusercontent.com/69086569/136694473-218060c5-fd87-4db9-aa2e-1b385eee582f.png)
![obraz](https://user-images.githubusercontent.com/69086569/136694481-160ceadd-03f9-4d08-85ce-50e2df8646bc.png)

Then restart the system. If you need to make some changes in configuration then disable the overlay (and restart the system), apply new configuration and enable the overlay again (and restart the system).

## Configuring and enabling sound visualization effects

One of unique HyperHDR feature is sound visualization on your ambient ecosystem. Digital capture devices are preferred as there is no analog sound filter at input available in the current version. To make it work you must make sure that the grabber receive audio stream. Be aware that some amplifiers like Denon can block it in typical configuration (use of ARC/EARC is necessary then).

Let's configure the hardware first in the 'Effect' tab. On the following screen I selected Ezcap 269 device. Do not confuse it with some other system devices.

Next we need to enable 'Activate' option and save our settings.

Navigate to the 'Remote control' tab and turn on video preview to verify result.

For the beginning use 'Equalizer' from the list to test if everything works OK.

If you activated & set up your grabber correctly and it receives a audio stream you should see jumping equalizer's bars.

If they are flat something is wrong. In 99% cases your grabber doesn't receive a sound. Navigate to the 'Logs' tab to confirm it. Otherwise you can have fun with other music effects. See them in the video visualizer to know how they work.

Let's see the logs...

It's a final confirmation: you have enabled some audio device and it works but it provides no sound...only silence. Maybe you've selected wrong device but more probably there is no sound on the grabber's input.


## Remotely controlling HDR tone mapping

You can remotely control the HDR tone mapping state using for example Home Automation system. If you are using Home Assistant and Denon amplifier, it's possible to automatically switch it depending on the actual video stream format (example).

Version 16 allows using simply GET requests.

Turning HDR tone mapping OFF:
````http://IP_OF_HYPERHDR:8090/json-rpc?request={%22command%22%3A%22videomodehdr%22%2C%22HDR%22%3A0}````


Turning HDR tone mapping ON:
````http://IP_OF_HYPERHDR:8090/json-rpc?request={%22command%22%3A%22videomodehdr%22%2C%22HDR%22%3A1}````


Getting HDR tone mapping state (search for videomodehdr property):
````http://IP_OF_HYPERHDR:8090/json-rpc?request={%22command%22%3A%22serverinfo%22}````