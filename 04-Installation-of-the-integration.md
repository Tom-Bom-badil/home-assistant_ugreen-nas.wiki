
## 📝 Before you begin (please read)

Good to know:

> - **All data stays strictly inside your local network.** The integration only communicates with your NAS and does not use any external services.
> - **The UGreen API is not publicly documented.** Not all features are covered yet, but the list of entities grows with each release. If an important value / entity / feature is missing, please open a discussion - ideally including the endpoint and an example response, if available.

<br/>

This checklist covers the most common setup pitfalls reported by integration users. Please review it before opening a discussion, as it helps avoid duplicate support requests:

- ✔️ **Create a dedicated NAS admin user:** This is not required, but highly recommended. Use a long, strong password to avoid conflicts with future UGOS user-setting changes.
- ✔️ **Avoid special characters in the password:** UGOS may truncate passwords containing certain special characters, such as `§` ([see discussion](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions/96#discussioncomment-14259316)). If you see `Connection refused` or `Unauthorized`, try a password without special characters.
- ✔️ **Disable 2FA for the user:** 2FA is the most common cause of setup issues. Automated integrations need to frequently (re-)log in, refresh tokens and poll the UGOS API, so 2FA is pointless here. Make sure 2FA is _**OFF**_ for the dedicated admin user.
- ✔️ **Disable UGOS “HTTP to HTTPS redirect”:** If this setting is enabled, API request and response ports will differ. Either keep it disabled or configure the integration strictly with HTTPS.

<br/>

## 🛠️ Step 1: Adding the integration to Home-Assistant

**Automatic:**

The integration is available on HACS as a default repository - just click this button:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_ugreen-nas&category=Integration)

1. Filter for the 'UGreen' integration in Marketplace (if you didn't use the button above).
2. Install the integration.
3. Restart Home-Assistant (only if asked to do so).

**Manual:**

1. Download the repository of the integration from [Github](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas).
2. Copy the folder `custom_components/ugreen` into your HA installation.
3. Restart Home-Assistant.

<br/>

## 🛠️ Step 2: Adding your NAS(es)

**At first add the integration to HA:**

   - **Automatic:**

     Just click this button:

     [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=ugreen)

   - **Manual:**

     - In Home Assistant, go to **Settings → Devices & Services → Add Integration**.
     - Search for **UGREEN NAS** and confirm.

**Then adopt and configure the NAS (for both, automatic and manual installation):**

  - Your NAS should be auto-detected by the integration's autodiscovery - just add it.
  - There are two configuration steps after adding it:

    - The first step covers important settings to connect to your NAS:<br/>
      <img width=50% alt="image" src="images/install_step_1.png" /><br/>
      Note #1: HTTPS and 2FA are optional.<br/>
      Note #2: The unique device name is used in entity ID's to distinguish between the NASes in Multi-NAS environments.<br/><br/>

    - Click **Submit** to go to step 2<br/><br/>

    - The second step contains optional settings (usually you can leave it to
      default or edit it at a later time again):<br/>
      <img width=50% alt="image" src="images/install_step_2.png" /><br/>
      Note: Users with limited database space should increase the polling interval for `state` entities from 5s to 15s or even 30s+. This will drastically reduce recorder writes and database size.<br/>
      `State entities` contain rather fast changing items, like CPU / RAM / Network load, temperatures etc, while `configuration entites` contain data that hardly change (NAS serial, firmware version, total RAM etc).<br/><br/>

    - Click **Submit** – done! ✅

<br/>

## 🛠️ Optional step 3: Copy / pasting the example dashboard

Once you have everything up and running, you can now proceed with

- creating your own dashboard by using the entities provided by the integration,
- or auto-adding entire device groups like `Disk 1` or `Pool 1` from the UGreen summary page of HA's 'Devices' section,
- or use copy / paste to go for the pre-made dashboard that we have prepared for you. 

The step-by-step instructions for the latter can be found [here](./05-The-premade-dashboard-page).

<br/>

## 🛠️ Troubleshooting

Common error messages:

| Issue                      | Possible Solution                                                     |
|----------------------------|-----------------------------------------------------------------------|
| `invalid_auth`             | Wrong username/password?                                              |
| `400 Bad Request`          | Mix up of http and https (set auto http:-->https: to off, try :9999)  |
| `500 Internal Server Error`| Two-factor authentication (2FA) set to off for this user? ¹           |
| `cannot_connect`           | Is your NAS reachable from Home Assistant?                            |
| Component not detected     | Restart Home Assistant and double-check your paths.                   |

For tracking down where your problem resides, please make sure to check [this discussion](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions/176) before opening an issue.

<br/>

## 🗣️ Feedback, Bugs & Ideas

Help us improve this integration! If you came across any difficulties: 👉 [Open a discussion on GitHub](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions)

<br/>

## ❤️ Thank You & Have Fun with the Integration! ❤️