# 📌 Troubleshooting in case of installation / auth errors<br/>

## ✅ **Most common errors:**

- **User** not admin or password containing special characters,
- **NAS network settings** not set to _Bridge mode → Virtual bridge → Linux bridge_<br/>(likely you see HA 'working fine' in your browser, but HA itself is blocked from reaching other devices on the network),
- **VM or Docker settings** wrong (ports not open, VM network not set to virtio or to your Linux bridge),
- **Wrong IP** (e.g. due to change by the _DHCP_ server - better work with fixed IP's),
- HA and NAS are on **different networks / IP ranges** (e.g. one is connected to Guest LAN / Wifi, the other to internal LAN).

As you can see, all of these errors that are not related to the integration itself; it's all about basic NAS, VM/Docker and HA configuration.
You might have the impression that your HA is running fine; but very often important settings are just wrong.

## Basic checks

### 🔧 Network related checks and settings on the NAS (use Web GUI)🔧

👉 Set the NAS webserver to listen to the standard UGOS ports (http 9999 and https 9443).<br/>
👉 Switch off automatic port redirection `http → https`:<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img img width=50% alt="image1" src="https://github.com/user-attachments/assets/e52b1b1d-d024-407b-a50c-5c589b16b309" /><br/>
👉 Set the NAS to a fixed IP, not DHCP. Check for proper DNS and gateway - in most cases, both point to your router.<br/>
👉 Temporarily switch off the internal firewall of the NAS.<br/>
👉 Set network to 'bridge mode' (_MUST_ be `Linux bridge`, _NOT_ `Macvlan`, even if you are a proud _Mac_ user (not kidding)).<br/><br/>

### 🔧 User related checks and settings on the NAS (use Web GUI) 🔧

👉 Create a dedicated admin user. _NO_ (!!!) special characters in the password of max 15 characters.<br/>
  - Make sure the separate admin user is _IN FACT_ admin.<br/>
  - Make sure the separate admin user has _NOT_ enabled Two-Factor-Athentication (2FA).<br/>
  - Make sure you are _REALLY_ not using _ANY_ special special characters in the password.<br/>
  - Make sure you can login with that user through the web GUI.<br/><br/>

### 🔧 If HA is running on the NAS: Network related checks and settings in HA🔧

👉 Make sure the VM/Docker network settings point towards your Linux bridge (virtio, vnet-bridgeX):<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img width=50% alt="image2" src="https://github.com/user-attachments/assets/69728dcf-0339-4790-86f6-0cf2f6ff3e91" /><br/>
👉 Set HA to a fixed IP, not DHCP. Check for proper DNS and gateway settings - in most cases, both point to your router.<br/>
👉 Both HA and the NAS need to be in the same IP network (e.g. 192.168.178.xxx).<br/><br/>

✅ At this point, try adding the NAS again in HA (best practice: restart HA before).<br/><br/>

## Advanced / more detailed checks

### 🔧 Preparations 🔧

👉 Open an Editor, write down the IP addresses of your NAS and of your Home-Assistant Instance.<br/>
👉 Manually retrieve the token that we will need later for more detailed checks:
  - Open the NAS Web UI in your browser and log in with your new admin user and password.
  - Press `F12` to open the Developer Tools, go to the 'Application' tab.
  - Use `Ctrl + F` to search for `api_token` (don't use any of the other tokens, they won't work here).<br/><br/><img src="https://github.com/user-attachments/assets/19582953-1790-4a2e-9242-34fc56d32d43" width="50%"/>
  - Double click the api_token and copy/paste it into your editor.<br>A typical token looks like _ABCDEF0123456789FEDCBA_<br/><br/>

### 🔧 The actual checks - let's simulate what the integration does 🔧

👉 **Can you ping HA from your NAS?<br/>**
  - Note that ssh access must be enabled on your NAS for this.<br/>This _MUST_ be done from a shell on the NAS; the ping results of other devices on the network are useless for this troubleshoting.
  - How-to: On a PC or other device on your network, open a shell (aka cmd, terminal) and type: `ssh username@nas_ip`.<br/>Then try to contact the HA instance: `sudo ping HA_ip`. Use Ctrl-C to stop pinging.
  - Example: `ssh tom@192.168.178.9` then login then `sudo ping 192.168.178.22`<br/>
  - Expected result: Pings passing through.<br/><img height="420" alt="image" src="https://github.com/user-attachments/assets/5eb2b187-f226-40e6-b902-62483c456735" />
  - In case of error: Fix your network settings.<br/><br/>

👉 If above step was successful: **Can you ping the NAS from HA? (the other direction)<br/>**
  - How-to: In HA, open a shell or terminal (via built-in ssh add-on or 'Open integrated terminal' in VS Code Server), then type: `ping nas_ip`.<br/>
  - Example: `ping 192.168.178.9`<br/>
  - Expected result: Pings passing through.<br/><img height="673" alt="image" src="https://github.com/user-attachments/assets/997e36eb-5393-4ac2-8b88-b7ba0ae78e79" />
  - In case of error: Fix your network settings.<br/><br/>

👉 If above step was successful: **Are you able to contact the NAS API from HA?**
  - How-to: Stay in the shell in Home Assistant, and contact the UGOS API by using<br/>`curl -k -X GET "http://nas_ip:nas_port/ugreen/v1/verify/heartbeat"`
  - Example: `curl -k -X GET "http://192.168.178.9:9999/ugreen/v1/verify/heartbeat"`
  - Expected result: A text response like this: `{"code":200,"msg":"success","data":{},"time":0.000002195}`:<br/><img height="81" alt="image" src="https://github.com/user-attachments/assets/8d0f4aab-89dc-4e56-980e-8ddf12e9a2d3" />
  - In case of error: Fix your network settings.<br/><img height="81" alt="image3" src="https://github.com/user-attachments/assets/aa617867-d071-4bf2-90ad-bdcbe22330b3" /><br/><br/>

👉 If above step was successful: **Are you able to contact the NAS API from HA with the user you created?**
  - How-to: Stay in the shell / terminal, and contact the api by using<br/>`curl -k -X GET "http://nas_ip:nas_port/ugreen/v1/sysinfo/machine/common?token=your_token"`
  - Example (http - use this first!): `curl -k -X GET "http://192.168.178.9:9999/ugreen/v1/sysinfo/machine/common?token=ABCDEF0123456789FEDCBA"`
  - Example (https): `curl -k -X GET "https://192.168.178.9:9443/ugreen/v1/sysinfo/machine/common?token=ABCDEF0123456789FEDCBA"`
  - Expected result: A long JSON string that contains various details on your NAS (e.g. name, owner, model).<br/><img height="326" alt="image" src="https://github.com/user-attachments/assets/81a70cd1-00b5-4f86-bae6-db845bc1dd46" />
  - In case of error: Check your user settings again.<br/><br/>


✅ The last step polls the data _EXACTLY_ like the integration does. If all of the above steps succeeded, and the integration is still not setting up: Please [create a discussion on the repo](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions).