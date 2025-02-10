## Home Assistant configuration
I assume you've already configured your lights in Home Assistant. The photo below shows Philips Hue lights connected via a ZigBee adapter.

<a href="https://github.com/user-attachments/assets/53de8fa8-67dd-4989-bc8e-784697b09650"><img src="https://github.com/user-attachments/assets/53de8fa8-67dd-4989-bc8e-784697b09650" width="80%" /></a><br/>

If the lights work properly in Home Assistant, you need to create one more thing necessary to support them in HyperHDR: `Long Lived Access Token`.
You will find the required option in the Home Assistant user security settings as in the screenshot below.
You must copy it immediately when creating and save it.

<a href="https://github.com/user-attachments/assets/73866d9d-4957-4986-9a8b-b5c3deddbdc4"><img src="https://github.com/user-attachments/assets/73866d9d-4957-4986-9a8b-b5c3deddbdc4" width="80%" /></a><br/>

## HyperHDR configuration

Open HyperHDR and go to LED Hardware. Select "Home Assistant" from the tab and then click the button to launch the configuration wizard.

<a href="https://github.com/user-attachments/assets/c2f858ad-6e48-4d08-a7de-349da2aef431"><img src="https://github.com/user-attachments/assets/c2f858ad-6e48-4d08-a7de-349da2aef431" width="80%" /></a><br/>

By clicking the `Select Home Assistant` button you can see the list of instances that HyperHDR has found and choose the one you are interested in. Then below you need to enter the `Long Lived Access Token` that you created earlier in Home Assistant. When finished click the `Continue` button.

<a href="https://github.com/user-attachments/assets/3e262c10-ebd9-4329-81a4-71c9893c968f"><img src="https://github.com/user-attachments/assets/3e262c10-ebd9-4329-81a4-71c9893c968f" width="80%" /></a><br/>

On the next page HyperHDR will display all the supported lights it found in the Home Assistant instance. Now you can assign them a default position to the screen and intuit each of them (it will be turned off and on) so you can see which lamp you are configuring. You can always fix this configuration later in the LED layout editor. When you are done, save your changes.

<a href="https://github.com/user-attachments/assets/688d20cb-5609-4067-ab07-884563be8e42"><img src="https://github.com/user-attachments/assets/688d20cb-5609-4067-ab07-884563be8e42" width="80%" /></a><br/>

Congratulations! That's all. In the options you can also:

- choose between the RGB or HSL model. Each of them behaves slightly differently and it also depends on the lamp model how/whether it supports it or not

- set `transition time` which will provide smoother color transitions at the expense of delay

- by default `brightness` is not dynamic and not depends on the brightness of the selected color. However, you can change it and force it to be dynamic.  
> [!CAUTION]
> Setting dynamic brightness (constant brightness = 0) doubles the communication overhead. May affect latency.

- if you want HyperHDR to restore to the original state it found at startup when turned off, check the option: `restore lights' original state when disabled`