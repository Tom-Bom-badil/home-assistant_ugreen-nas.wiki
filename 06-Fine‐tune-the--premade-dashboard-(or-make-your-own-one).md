> [!IMPORTANT]
> This page is currently undergoing a revision. Some features are only available in upcoming version v2026.05, which is currently in beta status.

# Fine-tuning your dashboard

Most likely, the pre-made dashboard will _not_ fit to your individual NAS configuration.

Users of the integration have reported a wide range of different setups - from 2-bay NAS with just one basic disk up to fully equipped 8-bays with two NVMe's (=10 disks).

There are just too many NAS models, NAS configurations and end device resolutions / aspect ratios out there to make a 'one-fits-all' dashboard.

In the default configuration, the dashboard is specifically configured for my own setup: A DXP4800+ with 2 NVME's and 2 SSD's (=4 disks in 2 pools with 2 volumes, no cache), usually displayed on my WQHD 16:9 PC screen. But as the entire dashboard is made of separate cards, it is easy to change and adjust this.

<br/><br/>

## 🛠️ Changing the picture

 To change the picture, go to `Settings > Devices and Services > UGREEN NAS > Your NAS > ⚙️`. In the bottom field, just enter a valid file name + extension for the picture to display (unfortunately, HA/Lovelace has no built-in function to just display a `select` drop down here):

<a href="images/05/changing_picture.png">
  <img width="50%" alt="Changing the picture" src="images/05/changing_picture.png" />
</a> 

This is a list of the default pictures that are shipped with the integration, including their file names (watch out: use exactly these file names!):

<a href="images/05/default_model_pics.png">
  <img width="100%" alt="Default picture file names" src="images/05/default_model_pics.png" />
</a>

 If you want to add your own pictures: Put it into HA's `www/community/ugreen` folder. This is the path where the example dashboard will look for any picture files.

_Note: After changing the picture, you might need to clear the browser cache or even hard-reload the page to make it appear._

<br/><br/>

## 🛠️ Changing the height of the entities section

<a href="images/05/changing_entities_height.png">
  <img width="100%" alt="Changing entities height" src="images/05/changing_entities_height.png" />
</a>

To change the height of the entities section, e.g. to make it fit to the bottom of the picture to the left, switch the dashboard to edit mode, click the card and change it's `max-height` in the YAML. Default is `48vh` (48% of viewport / screen height - you can also specify fractions like `45.75vh`):

<a href="images/05/changing_entities_height2.png">
  <img width="50%" alt="Changing entities height" src="images/05/changing_entities_height2.png" />
</a>

<br/><br/>

## 🛠️ Changing the number of disks / pools / volumes per row

The top-right section of the example dashboard consists of the 3 main cards A...C (the 'outer' cards), which have a pre-defined number of columns each.

<a href="images/05/column_layout_1.png">
  <img width="100%" alt="Editing page YAML" src="images/05/column_layout_1.png" />
</a>

While the total width of the outer cards is a static global setting in the card's YAML, the number of the inner columns / tiles is set _**per NAS**_. The inner cards are auto-distributed at same width, up to the maximum of columns per row you have specified for this NAS in its settings (`Settings > Devices and Services > UGREEN NAS > Your NAS > ⚙️`):

<a href="images/05/changing_tiles_count.png">
  <img width="50%" alt="Editing page YAML" src="images/05/changing_tiles_count.png" />
</a>

If the number of items (e.g. disks) exceeds the specified maximum, a new row of items will automatically be created. In case of less items than specified, the tiles will be made wider and distributed evenly in that row.

Adjusting the overall width of an outer card A / B / C: Put your dashboard in edit mode, click the card, and change the overall card width to your liking. The 'inner' cards will be auto-adjusted; the number of columns ('inner cards') per row remains the same.

_Example (disk columns increased from 4 to 5 on the NAS settings):_
<a href="images/05/optimization3.png">
  <img width="100%" alt="Editing page YAML" src="images/05/optimization3.png" />
</a>

<br/><br/>

## 🛠️ Creating your own dashboard controls

### Pre-made entitites for controls

The integration comes with some button and select entities that can be used for your own controls and actions:

- Fan mode controls:
  - sensor.`yournasname`_fan_mode (holds actual mode)
  - select.`yournasname`_fan_mode (holds all modes; triggers fan mode buttons)
  - button.`yournasname`_fan_mode_quiet (sets mode)
  - button.`yournasname`_fan_mode_default (sets mode)
  - button.`yournasname`_fan_mode_full_power (sets mode)

- Power mode controls:
  - sensor.`yournasname`_power_mode (holds actual mode)
  - select.`yournasname`_power_mode (holds all modes; triggers power mode buttons)
  - button.`yournasname`_power_mode_energy_saving
  - button.`yournasname`_power_mode_balanced
  - button.`yournasname`_power_mode_high_performance

- Power actions:
  - ~~select.`yournasname`_power_action~~ (I decided to remove this one - Lovelace has no way to bring up a confirmation for selects, so it would immediately shutdown / reboot the NAS after selection).
  - button.`yournasname`_power_action_shutdown (sets mode)
  - button.`yournasname`_power_action_wake_up (sets mode)
  - button.`yournasname`_power_action_reboot (sets mode)

- Others:
  - select.ugreen_nas_lovelace_device_select (Multi-NAS: holds all detected NAS; changes currently selected NAS for any actions and displaying)

<br/><br/>

### 🛠️ Using the pre-made entitites

For a device named `UGREEN NAS`, you could use the controls as follows (requires `button-card` installed):

```yaml
type: horizontal-stack

cards:

  - type: custom:button-card
    name: Quiet
    icon: mdi:fan-speed-1
    entity: sensor.ugreen_nas_fan_mode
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
    entity: sensor.ugreen_nas_fan_mode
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
    entity: sensor.ugreen_nas_fan_mode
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

_Result:_

<a href="images/05/button_example.png">
  <img height="120" alt="Fan mode buttons" src="images/05/button_example.png"/>
</a>

<br/><br/>

---

### 🛠️ Pre-made summary entities

In case you want to build an own visualization for NAS components, it is recommended to use the automatically generated `summary` entities:

<a href="images/05/summary_entities_overview.png">
  <img width="100%" alt="Fan mode buttons" src="images/05/summary_entities_overview.png"/>
</a>

Summary entities collect all entities of a specific component, and save them as own attributes:

<a href="images/05/summary_entities_details.png">
  <img width="100%" alt="Fan mode buttons" src="images/05/summary_entities_details.png"/>
</a>

All attributes are updated immediately when the corresponding entity is updated. That makes accessing all information on a specific NAS component pretty easy, as everything is stored at a central location.

> Note:
> Summary entities are excluded from the recorder, as this would log redundant data, increasing system load and doubling the size of your database.

There are many Lovelace cards around that can make use of entity attributes, like e.g. `custom:auto-entities` or the `custom:button-card` that are also used on the example dashboard.

### 🛠️ Using the summary entities

