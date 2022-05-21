## Make your Raspberry Pi system read-only
  
Raspberry Pi OS system has a very nice tool that you can use to enable/disable the read-only mode at will.

````sudo raspi-config````
  
It will protect your Raspberry Pi system from corruption if you don't have a dedicated & safe powering off mechanism for the Rpi. And will extend the life of your SD card since all writes will be stored in the memory.

![obraz](https://user-images.githubusercontent.com/69086569/136694469-67455167-c148-4eb5-9b5d-67268110d1d8.png)
![obraz](https://user-images.githubusercontent.com/69086569/136694473-218060c5-fd87-4db9-aa2e-1b385eee582f.png)
![obraz](https://user-images.githubusercontent.com/69086569/136694481-160ceadd-03f9-4d08-85ce-50e2df8646bc.png)

Then restart the system. If you need to make some changes in configuration then disable the overlay (and restart the system), apply new configuration and enable the overlay again (and restart the system).  