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


