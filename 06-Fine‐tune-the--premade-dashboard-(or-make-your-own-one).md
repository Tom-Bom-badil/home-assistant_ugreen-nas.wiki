
> [!IMPORTANT]
> This page is currently undergoing a revision. Due to the recent major changes and additions to the integration, some of the descriptions might be outdated.

## 🚀 Fan speed buttons

The entity `sensor.ugreen_nas_fans_system_mode` is containing the currently selected fan profile (quiet / default / full power). The integration also has 3 buttons for setting the profile, as shown on the main NAS device in `Settings > Devices and Services`. If you want to control the profile from the dashboard, you can add the buttons as follows (requires `button-card` installed):

```yaml
type: horizontal-stack
cards:
  - type: custom:button-card
    name: Quiet
    icon: mdi:fan-speed-1
    entity: sensor.ugreen_nas_fans_system_mode
    state:
      - value: quiet
        styles:
          card:
            - background-color: var(--success-color)
    tap_action:
      action: call-service
      service: button.press
      target:
        entity_id: button.ugreen_nas_fan_mode_quiet
  - type: custom:button-card
    name: Default
    icon: mdi:fan-speed-2
    entity: sensor.ugreen_nas_fans_system_mode
    state:
      - value: default
        styles:
          card:
            - background-color: var(--info-color)
    tap_action:
      action: call-service
      service: button.press
      target:
        entity_id: button.ugreen_nas_fan_mode_default
  - type: custom:button-card
    name: Full Power
    icon: mdi:fan-speed-3
    entity: sensor.ugreen_nas_fans_system_mode
    state:
      - value: full power
        styles:
          card:
            - background-color: var(--error-color)
    tap_action:
      action: call-service
      service: button.press
      target:
        entity_id: button.ugreen_nas_fan_mode_full_power
```

Result:

<img height="120" alt="image" src="https://github.com/user-attachments/assets/97ef495e-9c80-4404-87eb-d4486843e8d1" /><br/><br/>

## 🚀 Adjusting the example dashboard
<br/>

## 📌 Downloading the NAS picture

As the HA's Lovelace GUI uses a different configuration folder, the picture cannot be downloaded automatically. You can find a basic set of pictures [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/tree/main/www). Just download the pic you want, edit the card where the picture is supposed to be, and point the card settings to your download.<br/><br/><br/>

## 📌 Adjusting the top-right section of the dashboard

The top-right section of the example dashboard consists of 3 main cards A...C (the 'outer' cards). In the default configuration, it is specifically configured to my DXP4800+ with 2 NVME's + 2 SSD's: 4 disks, 2 pools, 2 volumes, no cache.<br/>

<img width="100%" alt="image10" src="https://github.com/user-attachments/assets/3e90dbd0-168a-47ba-afce-8f5f6734e90c" /><br/><br/>

<img width="100%" alt="image9" src="https://github.com/user-attachments/assets/ff8dfa1f-9a5b-4272-ba0d-9cfccbc0af58" /><br/><br/>

Users of the integration have reported a wide range of different configurations - from a 2-bay NAS with just one basic disk, up to fully equipped 8-bay NAS with 2 additional NVMe's (=10 disks). To cater for that, you can adjust the current settings of the outer cards to your specific needs / setup.

The basic concepts:

- The outer cards A / B / C have a fixed column count for the inner cards 1..n.
- The actual number of the 'inner cards 1..n in your systemm is automatically detected:<br/><br/>
  - If you have less disks / pools / volumes than the current setting of cards A / B / C, this will result in empty spaces.<br/>Solution: Adjust the overall width of the cards to fill the gaps.
  - If you have more disks / pools / volumes than the current setting of cards A / B / C, new rows are automatically created.<br/>The outer card becomes taller, possibly breaking the overall layout of your dashboard page.<br/>Solution: Adjust the number of columns inside the outer cards.

Here is how to do it:

- **Adjusting the overall width of an outer card A / B / C:** Put your dashboard in edit mode, click the card, and change the overall card width to your liking. The 'inner' cards will be auto-adjusted; the number of columns ('inner cards') per row remains the same.<br/><br/><img width="30%" alt="image7" src="https://github.com/user-attachments/assets/dc43abb6-c5b2-4366-ab3a-2a3b32a99a26" /><br/><br/>
- **Adjusting the number of inner cards 1..n:** Put your dashboard in edit mode, click the card, choose YAML editing, and adjust the number of columns to your liking. The width of the outer card will remain the same.<br/><br/><img width="30%" alt="image11" src="https://github.com/user-attachments/assets/5aecaf0e-c23c-43a2-9de6-7993c222b9f9" /><br/><br/>_Example: Change it to `6` for a DXP6800 with 6 plain HDD's, or to `8` for a DXP6800 with 6 HDD's + 2 NVMe's._<br/><br/><br/>

## 📌 Changing the height of the entities section

To change the height of the entities section, e.g. to make it fit to the bottom of the picture to the left, just edit the card and change the `height`and `max-height` values. Default is `55vh` (55% of the viewport (=HA-screen) height - you can also specify fractions like `45.75vh`):

<img width=100% alt="image" src="https://github.com/user-attachments/assets/61625422-bf1d-4f4c-b2e6-940ea9ed4130" />

<img width=50% alt="image" src="https://github.com/user-attachments/assets/09ac92a7-8d4c-4b7c-a680-295f71ad5021" />
