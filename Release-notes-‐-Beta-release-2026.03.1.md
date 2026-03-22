[ ToDo - work in progress ]

# Beta installation & reverting back to latest release

Note: For those folks who experimented with the integration before and have more than one NAS adopted: Please remove all NAS before proceeding. Single-NAS configurations should be converted automatically during the update process.

- Go to HACS,
- filter for `ugreen`, click the three-dots menu to the right,
- choose `Update information`, the click the menu again and choose `Redownload`,
- a window will appear that will let you choose any available Github release,
- pick the topmost item that is marked with `Pre-release` (usually on top of the list),
- choose `Download` and restart HA when asked to do so. Done.

You can revert back to the latest official release the same way (HACS will always replace the entire integration folder, so there will be no beta remains). Just choose the topmost **non**-Prerelease item in the list to do so.



<img width=40% alt="image1" src="https://github.com/user-attachments/assets/150e327d-03d3-4a50-aaf0-405af66d3fc6" />&nbsp;&nbsp;
<img width=40% alt="image2"  src="https://github.com/user-attachments/assets/aa8a78c4-ce68-4f08-86c8-b94ec796ad7f" />
