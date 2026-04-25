
## 📝 Before you begin (please read)

<br/>

> - **All data stay entirely within your local network.** This integration is made just for you and doesn't serve any external sites.
> - **The UGreen API is currently undocumented to the public**, so not all possibilities are covered yet. The list of entities is growing release by release, and we still have a long list of known endpoints that are not included yet. If you feel that something really important is missing, please create a new discussion and request for it (ideally along with the specific endpoint to query, and an example response (if available)).

<br/>

This is a list of suggested todo's and settings, based on the typical pitfalls during installation that integration users came across.

If you are running into trouble during the basic installation steps, please make sure to read this before creating a post on the discussions. This will also help us by avoiding duplicate (and therefore unnecessary) support questions:

- ✔️ **Create a dedicated admin user:** It is not required, but highly recommended to create a dedicated NAS admin user for this. Give it an long password (like 12...15 characters) that noone would ever be able to guess or brute-force. That way you don't interfere with any potentially incompatible user settings that UGOS updates might introduce in the future.
- ✔️ **Switch off 2-Factor-Authentication for that admin:** Make sure your dedicated admin user has set 2-factor authentication (2FA) to _**OFF**_ (!!!). Activated 2FA is the main source of support requests here. Unless you want to confirm every 5s a new login to your NAS (this is the normal polling interval), 2FA is pointless for an integration that regularly polls from the UGOS API.
- ✔️ **Follow UGreen's password policy:** Based on [this discussion](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions/96#discussioncomment-14259316) (backed by a support ticket issued to and answered by UGreen), UGOS truncates passwords that contain certain special characters (e.g., `§` - likely others, too). If you’re getting 'Connection refused' or 'Unauthorized' errors, please ensure that your admin user's password doesn’t include such special characters.
- ✔️ **Switch off 'http to https redirect' setting in UGOS:** If you are planning to use http instead of https, this NAS setting should _NOT_ be enabled, as request and response ports will be different by then. If you enable it anyways, make sure you are using https when setting up your NAS in the integration.

<br/>

## 🛠️ Step 1: Adding the integration to Home-Assistant

**Automatic:**

The integration is available on HACS as a default repository - just click this button:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tom-bom-badil&repository=home-assistant_ugreen-nas&category=Integration)

1. Filter for the 'UGreen' integration in HACS (if you didn't use the button above).
2. Install the integration.
3. Restart Home-Assistant (only if asked to do so).

**Manual:**

1. Download the repository of the integration from [Github](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas).
2. Copy the folder `custom_components/ugreen` into your HA installation.
3. Restart Home-Assistant.

<br/>

## 🛠️ Step 2: Adding your NAS(es)

**Automatic:**

Just click this button:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=ugreen)

**Manual:**

1. In Home Assistant, go to **Settings → Devices & Services → Add Integration**.
2. Search for **UGREEN NAS** and confirm.

**Adopt the NAS (for both, automatic and manual installation):**

1. Your NAS should be auto-detected by the integration's autodiscovery - just add it.
2. Configuration:
   - NAS IP (same as shown in browser for UGOS web GUI)
   - API port (default: `9999` - same as shown in browser for UGOS web GUI)
   - Admin username & password (make sure 2FA is disabled for this user)
   - Optional: Individual NAS name / entities prefix (useful for Multi-NAS environments)
   - Optional: Enable HTTPS if needed (depends on the port you are using)<br/><img width=50% alt="image" src="images/04/nas_settings.png" /><br/>
3. Click **Submit** – done! ✅

<br/>

## 🛠️ Optional step 3: Copy / pasting the example dashboard

Once you have everything up and running, you can now proceed with

- creating your own dashboard by using the entities provided by the integration,
- or auto-adding entire device groups like `Disk 1` or `Pool 1` from the UGreen summary page of HA's 'Devices' section,
- or use copy / paste to go for the pre-made dashboard that we have prepared for you. 

The step-by-step instructions for the latter can be found [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/05-%E2%80%90-The-premade-dashboard-page).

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