## 📌 Background & Limitations

- The UGreen API is currently undocumented to the public, so not all possibilities might be covered yet. However, the list of entities is growing release by release.
- UGREEN currently does **not provide a long-term access token** - so we decided to make a local **Docker Token Server** running on the NAS, taking care of that.
- **All data stays entirely within your local network.** This integration is made just for you and doesn't serve any external sites with data.

---

## 🎈 Before you begin

- It is not required, but highly recommended to create a new NAS user for this. Give it an extra-long password (like 12...15 characters) that noone would ever be able to guess or brute-force. That way you don't interfere with any potentially incompatible user settings UGOS updates might introduce in the future.
- **Important:** In any case - unless you want to confirm the login to your NAS **_every 5 seconds (!)_** for the next 24/7/365: Make sure the user you are using has set 2-factor authentication (2FA) to _**OFF**_ (!!!). Not kidding, activated 2FA is the main source of support requests here.

---

## 🐳 Step 1: Add the integration to Home-Assistant

**Automatic:**

The integration is available on HACS as a default repository:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_ugreen-nas&category=Integration)

1. Filter for the 'UGreen' integration in HACS (if you didn't use the button above).
2. Install the integration.
3. Restart Home-Assistant (only if asked to do so).

**Manual:**

1. Download the repository of the integration from [Github](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas).
2. Copy the folder `custom_components/ugreen` into your HA installation.
3. Restart Home-Assistant.

## 🐳 Step 2: Install the Docker UGREEN API Token Proxy

To let Home Assistant receive a valid authentication token, you need to run a local token server on the NAS.

1. Log in to your UGREEN NAS.
2. Install and open **Docker** (if not already installed).
3. Create a new project, e.g., `ugreen-access-token`.
4. Open the **Compose Editor** and copy/paste this (use the icon to the right to copy):
    
   ```yaml
   version: "3.8"
   services:
     token-api:
       image: ghcr.io/tom-bom-badil/ugreen_api_token_proxy:latest
       container_name: ugreen_api_token_proxy
       ports:
         - "4115:4115"
       environment:
         UGREEN_NAS_API_SCHEME: "https"
         UGREEN_NAS_API_PORT: "9443"
         UGREEN_NAS_API_VERIFY_SSL: "false"
         LOG_LEVEL: "info"
         TZ: "Europe/Berlin"
       extra_hosts:
         - "host.docker.internal:host-gateway"
       restart: unless-stopped
   ```

5. Adjust the settings under `environment` and other settings as/if needed:

   ```yaml
   environment:
     UGREEN_NAS_API_SCHEME: "https"  # only change scheme, port, sll if you know what you are doing
     UGREEN_NAS_API_PORT: "9443"
     UGREEN_NAS_API_VERIFY_SSL: "false"
     LOG_LEVEL: "info"               # default=info, set to debug if needed.
     TZ: "Europe/Berlin"             # MUST be a valid TZ entry - relevant for log only.
   ```

6. Click **Deploy** and start the container.

✅ If everything works correctly, you should see the following in the **Logs** tab:

```
Uvicorn running on http://0.0.0.0:4115 (Press CTRL+C to quit)
```

---

## 🐳 Step 3: Add your NAS to Home-Assistant

**Automatic:**

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=ugreen)

**Manual:**

1. In Home Assistant, go to **Settings → Devices & Services → Add Integration**.
2. Search for **UGREEN NAS** and confirm.
3. Configuration: Enter your connection details:  
   - NAS IP (same as shown in browser for UGOS web GUI)
   - API port (default: `9999` - same as shown in browser for UGOS web GUI)
   - Token port (default: `4115`, unless you changed it)
   - Admin username & password (make sure 2FA is disabled for this user)
   - Optional: Enable HTTPS and/or SSL Cert validation (usually not needed)
4. Click **Submit** – done!

---

## 🐳 Optional step 3: Set up your dashboard

You can either make your own dashboard by using any of the provided entities, add an entire device group like `Disk 1` or `Pool 1` from the UGreen summary page of HA's 'Devices' section, or use copy / paste to go for the example dashboard that we have prepared for you. The step-by-step instructions for the latter can be found [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/Example-Dashboard-Page) on the Project Wiki.

---

## 🛠️ Troubleshooting

**Important:** Based on [this discussion](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions/96#discussioncomment-14259316) (backed by a support ticket issued to and answered by UGreen), UGOS may truncate passwords that contain certain special characters (e.g., `§` - likely others, too). If you’re sure your credentials are correct, but get 'Connection refused' or 'Unauthorized' errors, please check that your password doesn’t include unusual special characters.

| Issue                      | Possible Solution                                                     |
|----------------------------|-----------------------------------------------------------------------|
| `invalid_auth`             | Wrong username/password? Is the token server running?                 |
| `400 Bad Request`          | Mix up of http and https (set auto http:-->https: to off, try :9999)  |
| `500 Internal Server Error`| Two-factor authentication (2FA) set to off for this user? ¹           |
| `cannot_connect`           | Is your NAS reachable from Home Assistant?                            |
| Token server not active    | Is the Docker container running correctly? Check the logs.            |
| Component not detected     | Restart Home Assistant and double-check your paths.                   |


¹ A) If you need 2FA for regular users, it’s recommended to create a dedicated admin user for this integration with a long, complex password that nobody else knows (20+ characters).<br/>
¹ B) There are a few reports to set 'UGREEN_NAS_API_SCHEME' in Docker to `http:` instead of `https:` in some installations - no clue why, internally it should always work with https:).

---

## 🗣️ Feedback, Bugs & Ideas

Help us improve this integration! If you came across any difficulties: 👉 [Open a discussion on GitHub](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions)

---

## ❤️ Thank You & Have Fun!
