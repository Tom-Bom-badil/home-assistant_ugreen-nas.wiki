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

<img height="120" alt="image" src="https://github.com/user-attachments/assets/97ef495e-9c80-4404-87eb-d4486843e8d1" />

## 🚀 Adjusting the example dashboard

The top-right section of the example dashboard consists of 3 main cards A...C (the 'outer' cards). In the default configuration, it is specifically made for my DXP4800+ with 2 NVME's + 2 SSD's: 4 disks, 2 pools, 2 volumes, no cache. Of course, you can adjust these settings to your specific needs / setup:<br/>

<img width="100%" alt="image10" src="https://github.com/user-attachments/assets/3e90dbd0-168a-47ba-afce-8f5f6734e90c" /><br/><br/>

<img width="100%" alt="image9" src="https://github.com/user-attachments/assets/ff8dfa1f-9a5b-4272-ba0d-9cfccbc0af58" /><br/><br/>

The number of items is automatically detected. For each item, a column with an 'inner' card 1..n is created inside the 'outer' cards A..C:<br/>

However, due to HA's fixed column layout, any additional cards will be put into new item rows, making the overall layout taller. Less items will also keep the current column layout, resulting in free space on the dashboard. If you want to adjust this behaviour, or even want to use the cards on your own dashboard page, it is important to understand where you can modify the layout:
<br/>
- To adjust the overall width of the 'outer' cards A, B and C, go to edit mode on the dashboard, edit the card and change the overall width to your liking. The width of the 'inner' cards will be auto-adjusted.<br/><br/><img width="30%" alt="image7" src="https://github.com/user-attachments/assets/dc43abb6-c5b2-4366-ab3a-2a3b32a99a26" /><br/><br/>
- To adjust the number of columns 1..n displayed inside each outer card A..C, switch to edit mode, go to the page YAML and adjust the number of columns to your liking:<br/><br/><img width="30%" alt="image11" src="https://github.com/user-attachments/assets/5aecaf0e-c23c-43a2-9de6-7993c222b9f9" /><br/><br/>_Example: Change it to `6` for a DXP6800 with 6 HDDs, or to `8` for a DXP6800 with 6 HDDs + 2 NVMe._<br/><br/>
