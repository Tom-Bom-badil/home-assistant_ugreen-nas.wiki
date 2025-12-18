# 📌 Troubleshooting the UGreen NAS Integration in case of installation / auth errors<br/>

## Basic checks

### 🔧 Network related checks and settings on the NAS (use Web GUI)🔧

👉 Set the NAS webserver to listen to the standard UGOS ports (http 9999 and https 9443).<br/>
👉 Switch off automatic port redirection `http → https`:<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img width=50% alt="image1" src="https://github.com/user-attachments/assets/5b966c6e-bbd0-4f77-884f-d9bf251d6590" /><br/>
👉 Set the NAS to a fixed IP, not DHCP. Check for proper DNS and gateway settings - in most cases, both point to your router).<br/>
👉 Temporarily switch off the internal firewall of the NAS.<br/>
👉 Set network to 'bridge mode' (_MUST_ be `Linux bridge`, not Macvlan, even if you are a proud _Mac_ user (not kidding)).<br/>

### 🔧 User related checks and settings on the NAS (use Web GUI) 🔧

👉 Create a separate admin user for the integration. Do _NOT_ (!!!period!!!) use _ANY_ special characters in the password; max 15 characters.<br/>
  - Make sure the separate admin user is _IN FACT_ admin.<br/>
  - Make sure the separate admin user has _NOT_ enabled Two-Factor-Athentication (2FA).<br/>
  - Make sure you are _REALLY_ not using _ANY_ special special characters in the password.<br/>
  - Make sure you can login with that user through the web GUI.<br/>

### 🔧 If HA is running on the NAS: Network related checks and settings in HA🔧

👉 Make sure the VM/Docker network settings point towards your Linux bridge (virtio, vnet-bridgeX):<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img width=50% alt="image2" src="https://github.com/user-attachments/assets/e6472c06-85b1-40a9-9e79-261a6e2e8d48" /><br/>
👉 Set HA to a fixed IP, not DHCP. Check for proper DNS and gateway settings - in most cases, both point to your router).<br/>
👉 Both HA and the NAS need to be in the same IP network (e.g. 192.168.178.xxx).

✅ At this point, try adding the NAS again to HA (best practice: restart HA before).<br/><br/>

## Advanced / more detailed checks

### 🔧 Preparations 🔧

👉 Open an Editor, write down the IP addresses of your NAS and of your Home-Assistant Instance.<br/>
👉 Manually retrieve the token that we will need later for more detailed checks:
  - Open the NAS Web UI in your browser and log in with your new dedicated admin user and password.
  - Press `F12` to open the Developer Tools, go to the 'Application' tab.
  - Use `Ctrl + F` to search for `static_token`.<br/><br/><img src="https://github.com/user-attachments/assets/19582953-1790-4a2e-9242-34fc56d32d43" width="50%"/>
  - Double click the static token and copy/paste it into your editor (without the leading & trailing "").<br>The plain Token should look like _ABCDEF0123456789FEDCBA_
<br/><br/>

### 🔧 Check #1: Network connection 🔧

👉 **Can you ping HA from your NAS?<br/>**
  - Note that ssh access must be enabled on your NAS for this.<br/>This _MUST_ be done from a shell on the NAS; the ping results of other devices on the network are useless.
  - How-to: On a PC or other device on your network, open a shell (aka cmd, terminal) and type: `ssh username@nas_ip`.<br/>Then contact HA: `ping HA_ip`.
  - Example: `ssh tom@192.168.178.9` then login then `ping 192.168.178.22`<br/>
  - Expected result: Pings passing through.<br/>
  - In case of error: Fix your network settings.

👉 **Can you ping the NAS from HA?<br/>**
  - How-to: In HA, open a shell or terminal (via built-in ssh or 'Open integrated terminal' in VS Code Server, then type: `ping nas_ip`.<br/>
  - Example: `ping 192.168.178.9`<br/>
  - Expected result: Pings passing through.
  - In case of error: Fix your network settings.

👉 **Are you able to contact the NAS API from HA?**
  - How-to: Stay in the shell / terminal, and contact the api by using `curl -X GET http://nas_ip:nas_port/ugreen/v1/verify/heartbeat`
  - Example: `curl -X GET http://192.168.178.9:9999/ugreen/v1/verify/heartbeat`
  - Expected result: A text response like this: `{"code":200,"msg":"success","data":{},"time":0.000002195}`.
  - In case of error: Fix your network settings.

👉 **Are you able to contact the NAS API from HA with the user you created?**
  - How-to: Stay in the shell / terminal, and contact the api by using `curl -k -X GET "http://nas_ip:nas_port/ugreen/v1/sysinfo/machine/common?token=your_token"`
  - Example (http - use this first!): `curl -k -X GET "http://192.168.178.9:9999/ugreen/v1/sysinfo/machine/common?token=ABCDEF0123456789FEDCBA"`
  - Example (https): `curl -k -X GET "https://192.168.178.9:9443/ugreen/v1/sysinfo/machine/common?token=ABCDEF0123456789FEDCBA"`
  - Expected result: A long JSON string that contains various details on your NAS (e.g. name, owner, model).
  - In case of error: If the above commands passed, there is something wrong with the token generation. --> create an issue on the repo

✅ **Most common network related errors:**
  - VM network settings not set to _Bridge mode_ / _Virtual bridge_ / _Linux bridge_ (usually HA can be reached from outside then, but can not reach out itself),
  - wrong IP (e.g. because of using _DHCP_ - better use fixed IP's),
  - HA and NAS are on _different networks_ / IP ranges (e.g. one is connected to Guest LAN / Wifi, the other to internal LAN).

👉 If all of the above succeeded, but the integration is still not setting up properly: Please [create a discussion on the repo](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions).
