Esp8266/ESP32 handshake option:  

![obraz](https://user-images.githubusercontent.com/69086569/205159682-cc6f661f-16d5-4eaf-8183-cbf71fd48183.png)

that allows:
- reset the ESP32/Esp8266 board at the beginning
- after the reset is performed, we read the initial HyperSerialEsp8266/HyperSerialESP32 boot message and check it
![obraz](https://user-images.githubusercontent.com/69086569/205159989-b6550c5f-52f7-4608-800d-ece7f497e799.png)

- if the board is not capable of the 2Mb speed (or any other speed set in HyperHDR) the user will see a warning 
![obraz](https://user-images.githubusercontent.com/69086569/205162012-1de8fa07-9029-43a3-8a65-c5970f21fb4b.png)

- after the LED device is stopper, we read the statistics (just wait few seconds). Still we maintain one way communication at the same time, because of problems with the performance of duplex for certain system/drivers. 

![obraz](https://user-images.githubusercontent.com/69086569/205161035-e0be7b4a-683e-477f-905b-3030b2541f1f.png)

![obraz](https://user-images.githubusercontent.com/69086569/205160361-2a26d880-0e38-4d32-add0-bcc6c297adf9.png)

  
--------------------------------------------------------------------------------------------------------------  

Also please check out other new feature added in the previous commit, that shows how many frames were dropped due to slow LED device or too high refresh rate set in the smoothing:

![obraz](https://user-images.githubusercontent.com/69086569/205162581-b6258af3-0636-4e41-a7aa-59235c3ab034.png)
