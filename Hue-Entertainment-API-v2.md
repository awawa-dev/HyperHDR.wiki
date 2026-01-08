HyperHDR supports Hue gradient light strips using the new Entertainment API V2, which should also work with other types of Philips lamps. You will need the Philips Hue app to configure your lights and bridge first. For Android, you can find it here: [link](https://play.google.com/store/apps/details?id=com.philips.lighting.hue2)

![obraz](https://user-images.githubusercontent.com/69086569/219888606-7a4ee792-380b-4435-b962-ecc93c956e63.png)


# Philips Hue app configuration

Now we configure Philips Hue app: create a new entertainment group and position our lights (you just need to keep them separated / one light per each channel).

| ![Screenshot_20230218_192135_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883948-349313e9-4a10-4232-95d4-1dc14925447f.jpg) | ![Screenshot_20230218_192148_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883953-a5e22ef1-e13e-4fbd-9f39-f33b63efa9dd.jpg) |
|--|--|
| ![Screenshot_20230218_192157_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883956-3d71767e-7633-4b91-a449-4283d2cfad37.jpg) | ![Screenshot_20230218_192214_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883961-153c4adb-ffe0-4fd4-bacd-9de401f25256.jpg) |
| ![Screenshot_20230218_192229_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883964-98dcf101-3d59-4fc6-bf35-3d2b9860f92f.jpg) | ![Screenshot_20230218_192256_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883968-0bd5c4bf-f3bf-47c6-b646-f6dcbc4ec596.jpg) |
| ![Screenshot_20230218_192314_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883971-e71c06ff-5391-48b1-93c5-91d43756490b.jpg) | ![Screenshot_20230218_192355_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883973-12aa077d-b3b7-4543-926c-b8ab81c6fcb5.jpg) |
| ![Screenshot_20230218_192426_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883976-744d2882-9095-4262-b94b-a497cdf5e71d.jpg) | ![Screenshot_20230218_192550_com philips lighting hue2](https://user-images.githubusercontent.com/69086569/219883978-9d7cbafb-cdeb-427e-89a2-cb6437a36b91.jpg) |


# HyperHDR configuration  

Exit Philips Hue app. Open HyperHDR configuration page.  
If you are using multiple light sources, create a new instance, start it and switch to it using the menu in the top-left section.  
![Clipboard01](https://user-images.githubusercontent.com/69086569/219883883-f219985f-70d4-405a-b30d-6571a0f35f13.jpg)  

Go to *LED Hardware* tab. In the *controller type* select `philipshue` and check both `Use Hue Entertainment API` and ```Use Hue Entertainment API V2```

> [!TIP]
> If you decide to disable the linear output for the Hue lamps there, you can choose to increase the gamma in the processing tab, for example, to 2.2. Disabling this option is recommended because then the gamma is taken into account during the smoothing process. If it is enabled, it is applied afterward at the final stage before sending the colors to the lamp, which may result in slightly less smooth color transitions.

![Clipboard02](https://user-images.githubusercontent.com/69086569/219883885-404e5504-815b-411d-9519-6632316b41a8.jpg)

Your Hue bridge should be found. Otherwise you must put its IP address manually. Now click on the `Create a new User and clientkey` button. In the next step, you will be asked to press a button on the Hue bridge.
![Clipboard03](https://user-images.githubusercontent.com/69086569/219883888-8ead1232-83d0-4e4d-8ce2-db8d635e1d60.jpg)

You should find your Hue entertainment group here. Click on the `Use configuration ID` button.  
![Clipboard04](https://user-images.githubusercontent.com/69086569/219883889-1b7ae800-2210-4aa7-80da-559c180f2ee2.jpg)  

Now you can configure your lights (channels) position and size. You can also edit it more precisely in the next step. Save your configuration now.  
![Clipboard05](https://user-images.githubusercontent.com/69086569/219883891-cef6e113-5643-4098-87ee-71fbc86e5083.jpg)

If you are not satisfied with the position of the Hue lamp or the area of the screen it reflects, go to the `LED Hardware` tab then select `LED Layout` on the top. Click on the `Zoom` button to make the editor more accessible and readable. Right-click on the selected lamp. Now you can change its position, size and force identification (blinking).
![Clipboard06](https://user-images.githubusercontent.com/69086569/219889767-933995e8-b5cf-4108-b2a1-b222b6151b49.jpg)
