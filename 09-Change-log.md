# Changes in v2026.05


## 👉 Breaking changes


### Renamed fan, power mode and power action entities

Some entity IDs were renamed for consistency:

- `sensor.<nas>_fans_system_mode` → `sensor.<nas>_fan_mode`
- `button.<nas>_power_high_performance` → `button.<nas>_power_mode_high_performance`
- `button.<nas>_power_balanced` → `button.<nas>_power_mode_balanced`
- `button.<nas>_power_energy_saving` → `button.<nas>_power_mode_energy_saving`
- `button.<nas>_shutdown` → `button.<nas>_power_action_shutdown`
- `button.<nas>_wake_up` → `button.<nas>_power_action_wake_up`
- `button.<nas>_reboot` → `button.<nas>_power_action_reboot`

If you use custom dashboards or automations, please update these entity IDs manually. The code of the pre-made dashboard on the Wiki has already been updated.


## 👉 For end users


### New buttons for setting power modes (see discussion #218)
Three new buttons have been added to allow changing the NAS power settings (High Performance, Balanced, Energy Saving).

- Either use `Settings > Devices and Services > Ugreen NAS > [Your NAS]` and add the entire block to your dashboard:<br/><br/><img width="200" alt="image" src="https://github.com/user-attachments/assets/b4ecc6c2-53aa-416b-89da-8061d004bb9d" />
- ... or add your individual buttons as shown [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/06-Fine%E2%80%90tune-the--premade-dashboard-(or-make-your-own-one)#-fan-speed-buttons) as an example for the fanspeeds (it's working the same way, just use the new power mode buttons instead).


### Statistics have arrived (see discussion #216)
This was just overlooked before. Numeric entities will now generate statistics data through the recorder. To check out which entities are affected/available, go to `Developer Tools > Statistics` and filter for your NAS name (default: UGreen NAS, unless you changed it).

<img width="100%" alt="image2" src="https://github.com/user-attachments/assets/c6a55558-8e77-43c3-9b23-15ea2ea83306" />

_Note: Due to the short time the feature is available, I didn't test this extensively. It would be interesting to see how much a long-term statistics affects speed on slower systems._


### Updated the [Wiki](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki)

With the introduction of all those recent new and changed features, the Wiki became more and more outdated. Most of the documents have already been revised; what is left is the [Fine-tuning the dashboard](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/06-Fine%E2%80%90tune-the--premade-dashboard-(or-make-your-own-one)) page, which still requires some more editing (on my ToDo list).



## 👉 Internal changes

### Preparations for next version of custom:button-card (see [here](https://github.com/custom-cards/button-card/issues/1153))

The next version of custom:button-card (v7.1 is currently on beta 2), dashboards will be able to read Template YAML from a local files. This will make the creation of the example dashboard _way_ easier - instead of copying hundreds of code lines, it just 2 lines to add into the RAM YAML. The rest is now done by the integration (delivery of the code, making code available to the dashboard etc). The template YAML is already in this release; all we need to change over is the release of the new button-card.


Special thanks go to:
_@FrancescoMasi @JochenGr_
