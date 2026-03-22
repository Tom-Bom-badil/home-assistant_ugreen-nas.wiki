_[ This page is work in progress. ]_

# 👉 Beta installation & reverting back to latest release

Note: For those folks who experimented with the integration before and have more than one NAS adopted: Please remove all NAS before proceeding. Single-NAS configurations _should_ be converted automatically during the update process , but if you want to be on safe side, remove it as well.

- Go to HACS,
- filter for `ugreen`, click the three-dots menu to the right,
- choose `Update information`, the click the menu again and choose `Redownload`,
- a window will appear that will let you choose any available Github release,
- pick the topmost item marked with `Pre-release`,
- choose `Download` and restart HA when asked to do so. Done.

You can revert back to the latest official release the same way (HACS will always replace the entire integration folder, so there will be no beta remains). Just choose the topmost **non**-Prerelease item in the list to do so.

# 👉 Changes to the NAS adoption

When adopting a NAS, there is a new mandatory field 'Unique device name'. It is prefilled with `UGREEN NAS` to make the new integration compatible with older versions. It is recommended to leave it at the beginning at the default value (unless you are adding more than 1 NAS - then the second onwards need a different name).

<img width=40% alt="image1" src="https://github.com/user-attachments/assets/150e327d-03d3-4a50-aaf0-405af66d3fc6" />

The device name has 2 purposes:

- It is used for grouping all device-, sub-device and entity information in 'Devices and Services > UGreen'.
- It is used as prefix in the names of all NAS entities.<br/>Example: If you call your device 'Basement NAS', all its entities will be prefixed with `basement_nas_`. The former entity `sensor.ugreen_nas_cpu_model` (with a fixed `ugreen_nas_` prefix) is from now on called `sensor.basement_nas_cpu_model`. That makes the addressing of a particular entity on a particular device pretty easy.

Once a NAS is adopted, you should be able to filter for its entities in the developer tools (e.g. just filter for `basement`). If you have your own dashboard, you are done. If you are a user of my 'Example dashboard', proceed to the configuration instructions below.

_p.s. Above prefix is the reason why the default device name is 'UGREEN NAS' - if you keep it, all entities will have the same names as before the update, and everything works as before: The old `sensor.ugreen_nas_cpu_model` will keep its name also in the new integration version._

# 👉 Changes to the NAS configuration

This section only applies to users of the 'Example dashboard'. Before you proeed, please make sure you run through both steps in the [dashboard installation instructions](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/Release-notes:-Dashboard-v2026.03.1) again (both the template code and page code have been updated for Multi NAS).

As you can see, a new dropdown will let you choose any configured NAS.

<img width=90% alt="image3" src="https://github.com/user-attachments/assets/22541257-b4de-444e-ab81-718ba324e6f9" />

The default dashboard is made for my DXP4800+. This will of course not fit to all configurations out there - so there are now some new configuration options available (before, you had to configure this by editing the page YAML). Just go to `Devices and Services > UGreen`, click the gear icon to the right of the NAS name, and you will be presented with the advanced settings:

<img width=40% alt="image2"  src="https://github.com/user-attachments/assets/aa8a78c4-ce68-4f08-86c8-b94ec796ad7f" />

- New options let you choose the maximum number of tiles to show in one row on the top-right of the dashboard: Disks, Pools, Volumes (default: 5, 2, 2). If the number of tiles exceeds this value, a new line will be created automatically.
- Also, you can specify an individual picture to be displayed for this specific NAS (bottom left of the dashboard). Just copy the desired picture to `www/community/ugreen` and specify the file name here.

Side note: I have designed the dashboard in the way that every element is a separate card. So it is easy to move / edit / delete any card to suit your individual ideas.