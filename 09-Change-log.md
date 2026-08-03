# Changes in v2026.08

> [!IMPORTANT]
> If you are using the premade / example dashboard, please replace your existing code of both the Dasboard YAML and the Page YAML after updating the integration with the [latest code](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/05-The-premade-dashboard-page#%EF%B8%8F-step-1-the-button-card-template). Just copy/paste the new code over the existing one.

<img alt="image1" src="https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/images/10/2026-08-01_dashboard.png" />

## Credits

Special thanks for ideas, feature requests and testing go out to: @WyriHaximus (#239), @mattbue (#223 and #241) and @LainX84 (#227).

## New features

### 👉 Stand-alone disk support

* Added support for disks that are installed in the NAS but are not assigned to a storage pool or SSD cache.
* Added a **Stand-alone disks: Adopt** button to detect and add currently unassigned disks.
* Adopted disks are represented as separate Home Assistant devices with their own configuration, status, performance and S.M.A.R.T. entities.
* Manufacturer, model and serial number are added to the device information where available.
* Added an individual **Forget** button for every adopted stand-alone disk.
* Forgetting a disk also removes its associated entities and device-registry entry.

### 👉 Backup task monitoring and control

* Added automatic discovery of configured UGOS **Sync & Backup** tasks.
* Added one sensor for every discovered backup task.
* Backup task sensors report the following states:

  * `running`
  * `successful`
  * `failed`
  * `disabled`
  * `never_run`
* Backup task sensors provide additional information including:

  * current progress
  * source and destination
  * protocol and backup type
  * configured schedule
  * last and next backup
  * duration and message of the latest run
  * history of the five most recent completed runs
* Added a **Backup Task** select entity for choosing a backup task.
* Added global **Backup: Start** and **Backup: Stop** buttons for the selected task.
* Starting a backup task that is already running is now ignored.
* Added a **Show Connections of All Users** sensor reflecting the corresponding UGOS administrator-mode setting.
* Added the new entity category `Backup` for all backup-related entities.
* Added a dedicated color for backup entities to the supplied dashboard button-card template.

  <img alt="image1" src="https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/images/10/2026-08-01_new_backup_jobs.png" />

You can find the code for the above card [here](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/wiki/06-Fine%E2%80%90tune-the--premade-dashboard-(or-make-your-own-one)#%EF%B8%8F-using-the-control-entities).

> [!NOTE]
> The UGOS API limits the reported backup tasks to the currently logged on user only. There is no known way (not even in the UGOS Web GUI or the UGOS app made by Ugreen) to display _all_ configured backups of _all_ users.

### 👉 Extended disk and volume monitoring

* Added **Read IOPS**, **Write IOPS** and **Utilization** sensors for disks.
* Added **Read IOPS**, **Write IOPS** and **Utilization** sensors for volumes.
* Added additional disk information and S.M.A.R.T. entities:

  * firmware version
  * power-on count
  * result of the latest S.M.A.R.T. test
  * date of the latest S.M.A.R.T. test
  * date of the next scheduled S.M.A.R.T. test

## Improvements

###  👉 Storage discovery and disk mapping

* Improved matching of disks across the different UGOS API responses.
* Storage discovery now supports systems without storage pools instead of stopping when no pool is returned.
* Pool disks, cache disks and stand-alone disks now use a shared and more robust discovery implementation.
* Added better handling for incomplete or unavailable pool and disk API responses.
* Disk status and S.M.A.R.T. result codes are now mapped to more descriptive states.

###  👉 Storage summary sensors

* Disk summary names are now derived from their physical SATA or NVMe slots where possible.
* Pool summaries now include:

  * member disk names
  * physical member slots
* Capacity information is presented more consistently as:

  * Size
  * Used
  * Free
* Raw capacity values in bytes are retained as additional attributes.
* Frequently changing performance values such as transfer rates, IOPS and utilization are no longer duplicated in summary attributes.
* Improved handling of missing, unknown and unavailable child entities.

###  👉 Home Assistant device pages

* Added the NAS web interface as the device configuration URL.
* Home Assistant now displays a **Visit** link on the main NAS device page.

### 👉 Naming corrections

* Renamed LAN `Model` to `Mode`.
* Renamed disk `Pool Name` to `On Pool`.
* Renamed disk `Used For` to `Used In`.

## Internal improvements

* Consolidated backup polling into the existing configuration coordinator.
* Centralized backup task discovery and shared backup data handling.
* Added dynamic entity descriptions for backup task sensors, selection and controls.
* Removed temporary diagnostic logging used during backup implementation.
* Improved entity and device cleanup when removing stand-alone disks.
* Refactored and formatted several integration modules for improved readability and maintainability.

## Version

* Updated integration version from `v2026.07.1` to `v2026.08.1`.


---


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
- ... or add your individual buttons as shown [here](./06-Fine‐tune-the--premade-dashboard-(or-make-your-own-one)#%EF%B8%8F-using-the-control-entities) as an example for the fanspeeds (it's working the same way, just use the new power mode buttons instead).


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
