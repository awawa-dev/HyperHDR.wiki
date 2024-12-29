Start HyperHDR, select the Adalight LED driver but do not save changes and expand the output port list.  
You should find your Zigbee coordinator. Note the path, in this example it is `/dev/ttyACM0`:
<a href=""><img src="https://github.com/user-attachments/assets/31f4e494-68dd-4b2b-9c0d-73ba0865b32d" width="80%"/></a>

Install necessary components:
```
sudo apt update && sudo apt install -y curl
sudo curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y mosquitto nodejs git make g++ gcc libsystemd-dev
```

Install Zigbee2MQTT:
```
sudo mkdir /opt/zigbee2mqtt
sudo chown -R ${USER}: /opt/zigbee2mqtt
git clone --depth 1 https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt
cd /opt/zigbee2mqtt && npm ci && npm run build
```

Mosquitto configuration example (replace user hyperhdr and password with your choice ⚠️):
```
echo "allow_anonymous false" | sudo tee /etc/mosquitto/conf.d/default.conf
echo "password_file /etc/mosquitto/passwd" | sudo tee -a /etc/mosquitto/conf.d/default.conf
echo "hyperhdr:CHANGE_THIS_PASSWORD" | sudo tee /etc/mosquitto/passwd
sudo mosquitto_passwd -U /etc/mosquitto/passwd
sudo systemctl restart mosquitto
```