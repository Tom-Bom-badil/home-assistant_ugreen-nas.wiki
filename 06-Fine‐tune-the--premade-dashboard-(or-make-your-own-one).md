
<br/>

Most likely, the pre-made dashboard will _not_ fit your individual NAS configuration and design needs:

<a href="images/05/example_dashboard.png">
  <img alt="Example dashboard" src="images/05/example_dashboard.png" />
</a>

<br/>There are just too many NAS models, NAS configurations and display resolutions / aspect ratios out there to make a 'one-size-fits-all' dashboard.

Users have reported a wide range of setups - from 2-bay NAS systems with a single basic disk to fully equipped 8-bay models with two additional NVMe SSDs (=10 disks total) plus UPS, external HDD for backups and GPU connection. Some use 4:3 screens, some 16:9, some wide screens. Some just want to work on their smartphone.

In the default configuration, the pre-made example dashboard is specifically configured for my own setup: A DXP4800+ with 2 NVME's and 2 SSD's (=4 disks in 2 pools with 2 volumes, no cache), usually displayed on my WQHD 16:9 PC screen. But as the entire dashboard is made of separate cards, it is easy to change and adjust this configuration to your needs.

<br/>

## 🛠️ Changing the picture

<br/>

To change the picture, go to `Settings > Devices and Services > UGREEN NAS > Your NAS > ⚙️`. In the bottom field, just enter a valid file name + extension for the picture to display (unfortunately, HA/Lovelace has no built-in function to just display a `select` drop down here):

<a href="images/05/changing_picture.png">
  <img width="50%" alt="Changing the picture" src="images/05/changing_picture.png" />
</a> 

This is a list of the default pictures that are shipped with the integration, including their file names (watch out: use exactly these file names!):

<a href="images/05/default_model_pics.png">
  <img width="100%" alt="Default picture file names" src="images/05/default_model_pics.png" />
</a>

If you want to add your own pictures: Put your image into HA's `www/community/ugreen` folder. This is the path where the example dashboard will look for any picture files.

_Note: After changing the picture, you might need to clear the browser cache or even hard-reload the page to make it appear._

<br/>

## 🛠️ Changing the height of the entities section

<br/>

<a href="images/05/changing_entities_height.png">
  <img width="100%" alt="Changing entities height" src="images/05/changing_entities_height.png" />
</a>

To change the height of the entities section, e.g. to make it fit to the bottom of the picture to the left, switch the dashboard to edit mode, click the card and change its `max-height` in the YAML. Default is `48vh` (48% of viewport / screen height - you can also specify fractions like `45.75vh`):

<a href="images/05/changing_entities_height2.png">
  <img width="50%" alt="Changing entities height" src="images/05/changing_entities_height2.png" />
</a>

<br/><br/>

## 🛠️ Changing the number of disks / pools / volumes per row

<br/>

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

<br/>

## 🛠️ Creating your own dashboard controls

<br/>

### The pre-made entities for controls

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

<br/>

### 🛠️ Example: Using the control entities

<br/>

---

**Example 1: Displaying fan mode buttons**

This is an example how to use above mentioned entities for fan control (replace the `ugreen_nas` in the entity names with the name of your NAS, this particular (small) example doesn't auto-discover it).

<br/>**Installation:**
- make a new card on any dashboard
- choose 'Show code editor' (bottom left)
- delete the auto-generated code
- copy/paste the following code into the editor
- save, done

<details>
<summary>Click here to show / hide the final card code - use the button to the right to copy all at once</summary>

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
</details>

_Result - 3 buttons that control the system's fan settings:_

<a href="images/05/button_example.png">
  <img height="120" alt="Fan mode buttons" src="images/05/button_example.png"/>
</a>

<br/>

---

<br/>

**Example 2: Displaying backup overview and control entities**

The new _backup management_ feature introduced with v2026.08 comes with one entity per configured backup (click it, choose 'details' in the menu to see the attributes). Also, a new select has been added to select from all auto-detected backups, along with a 'start' and a 'stop' button.

<br/>**Installation:**
- make a new card on any dashboard
- choose 'Show code editor' (bottom left)
- delete the auto-generated code
- copy/paste the following code into the editor
- save, done

<details>
<summary>Click here to show / hide the final card code - use the button to the right to copy all at once</summary>

```yaml
type: custom:button-card
entity: none
show_icon: false
show_name: false
show_state: false
show_label: false
tap_action:
  action: none
hold_action:
  action: none
double_tap_action:
  action: none
triggers_update: all
styles:
  card:
    - background: '#283235'
    - border: 1px solid "#808080"
    - border-radius: 12px
    - box-shadow: none
    - padding: 0.8vh 0.8vw
    - overflow: hidden
    - display: |
        [[[
          const slug =
            states['select.ugreen_nas_lovelace_device_select']
              ?.attributes?.selected_slug || 'ugreen_nas';

          return states[`select.${slug}_backup_task`]
            ? 'block'
            : 'none';
        ]]]
  grid:
    - grid-template-areas: |
        "backup_select backup_action"
        "backup_history backup_history"
    - grid-template-columns: 2fr 1fr
    - grid-template-rows: 5.5vh 13em
    - column-gap: 0.6vw
    - row-gap: 0.6vh
    - align-items: stretch
custom_fields:
  backup_select:
    card:
      type: custom:button-card
      entity: none
      tap_action:
        action: none
      hold_action:
        action: none
      double_tap_action:
        action: none
      styles:
        card:
          - height: 5.5vh
          - background: transparent
          - box-shadow: none
          - border: none
          - padding: 0
          - margin: 0
          - border-radius: 0
        grid:
          - grid-template-areas: '"backup_task"'
          - grid-template-columns: 1fr
          - grid-template-rows: 5.5vh
          - align-items: center
      custom_fields:
        backup_task:
          card:
            type: entities
            entities:
              - name: Backup Task
                entity: |
                  [[[
                    const slug =
                      states['select.ugreen_nas_lovelace_device_select']
                        ?.attributes?.selected_slug || 'ugreen_nas';

                    return `select.${slug}_backup_task`;
                  ]]]
                card_mod:
                  style:
                    .: |
                      :host {
                        border: none !important;
                        box-shadow: none !important;
                      }
                    hui-generic-entity-row $: |
                      state-badge {
                        display: none !important;
                      }
                    ha-select $ ha-picker-field $ ha-combo-box-item $: |
                      md-item {
                        min-height: 2em !important;
                      }
                    ha-select $ ha-picker-field $ ha-combo-box-item $ md-item $: |
                      .text {
                        text-align: left !important;
                      }
                    ha-select $ ha-picker-field $: |
                      ha-combo-box-item > span[slot="overline"],
                      ha-combo-box-item > span[slot="headline"] {
                        display: block !important;
                        max-width: calc(100% - 24px) !important;
                        white-space: nowrap !important;
                        overflow: hidden !important;
                        text-overflow: ellipsis !important;
                        color: lightgrey !important;
                      }

                      ha-svg-icon.arrow {
                        margin-left: auto !important;
                        margin-right: -10px !important;
                        flex: 0 0 auto !important;
                      }
                    ha-select $: |
                      ha-picker-field {
                        background: transparent !important;
                        --ha-color-form-background: transparent !important;
                        --ha-color-form-background-hover: transparent !important;
                        --ha-color-form-background-focus: transparent !important;
                      }

                      ha-dropdown-item .content {
                        color: lightgrey !important;
                      }

                      ha-dropdown-item[selected] .content {
                        color: green !important;
                      }

                      ha-dropdown-item,
                      ha-dropdown-item .content {
                        background: #283235 !important;
                      }
                    ha-select $ ha-dropdown $: |
                      #menu {
                        background: #283235 !important;
                      }

                      wa-popup::part(popup) {
                        background: #283235 !important;
                      }
            card_mod:
              style: |
                ha-card {
                  height: 5.5vh;
                  background: transparent;
                  border: none;
                  box-shadow: none;
                }

                #states {
                  padding: 0 !important;
                }
  backup_action:
    card:
      type: custom:button-card
      entity: none
      show_icon: true
      show_name: true
      triggers_update: all
      name: |
        [[[
          const slug =
            states['select.ugreen_nas_lovelace_device_select']
              ?.attributes?.selected_slug || 'ugreen_nas';

          const taskSelect = states[`select.${slug}_backup_task`];
          const taskId = String(
            taskSelect?.attributes?.selected_task_id ?? ''
          );
          const protocol = String(
            taskSelect?.attributes?.selected_protocol ?? ''
          );

          const sensor = Object.values(states).find((state) =>
            state.entity_id.startsWith(`sensor.${slug}_`) &&
            state.attributes?.UGNAS_part_category === 'Backup' &&
            String(state.attributes?.task_id ?? '') === taskId &&
            (
              !protocol ||
              String(state.attributes?.protocol ?? '') === protocol
            )
          );

          return sensor?.state === 'running'
            ? 'Stop'
            : 'Start';
        ]]]
      icon: |
        [[[
          const slug =
            states['select.ugreen_nas_lovelace_device_select']
              ?.attributes?.selected_slug || 'ugreen_nas';

          const taskSelect = states[`select.${slug}_backup_task`];
          const taskId = String(
            taskSelect?.attributes?.selected_task_id ?? ''
          );
          const protocol = String(
            taskSelect?.attributes?.selected_protocol ?? ''
          );

          const sensor = Object.values(states).find((state) =>
            state.entity_id.startsWith(`sensor.${slug}_`) &&
            state.attributes?.UGNAS_part_category === 'Backup' &&
            String(state.attributes?.task_id ?? '') === taskId &&
            (
              !protocol ||
              String(state.attributes?.protocol ?? '') === protocol
            )
          );

          return sensor?.state === 'running'
            ? 'mdi:stop-circle'
            : 'mdi:play-circle';
        ]]]
      styles:
        card:
          - min-height: 2em
          - height: 2.75em
          - padding: 0 0.6vw
          - margin-top: 0.8vh
          - overflow: hidden
          - border-radius: 12px
          - background-color: transparent
          - border-color: '#808080'
          - border-style: solid
          - border-width: 2px
          - color: white
        grid:
          - grid-template-areas: '"i n"'
          - grid-template-columns: 1.2vh 1fr
          - column-gap: 0.4vw
          - align-items: center
        icon:
          - width: 1.62vh
          - color: |
              [[[
                const slug =
                  states['select.ugreen_nas_lovelace_device_select']
                    ?.attributes?.selected_slug || 'ugreen_nas';

                const taskSelect =
                  states[`select.${slug}_backup_task`];

                const taskId = String(
                  taskSelect?.attributes?.selected_task_id ?? ''
                );
                const protocol = String(
                  taskSelect?.attributes?.selected_protocol ?? ''
                );

                const sensor = Object.values(states).find((state) =>
                  state.entity_id.startsWith(`sensor.${slug}_`) &&
                  state.attributes?.UGNAS_part_category === 'Backup' &&
                  String(state.attributes?.task_id ?? '') === taskId &&
                  (
                    !protocol ||
                    String(state.attributes?.protocol ?? '') === protocol
                  )
                );

                return sensor?.state === 'running'
                  ? 'var(--error-color)'
                  : 'green';
              ]]]
        name:
          - font-size: 1.25vh
          - font-weight: 300
          - justify-self: center
      tap_action:
        action: call-service
        service: button.press
        confirmation:
          text: |
            [[[
              const slug =
                states['select.ugreen_nas_lovelace_device_select']
                  ?.attributes?.selected_slug || 'ugreen_nas';

              const taskSelect =
                states[`select.${slug}_backup_task`];

              const taskId = String(
                taskSelect?.attributes?.selected_task_id ?? ''
              );
              const protocol = String(
                taskSelect?.attributes?.selected_protocol ?? ''
              );

              const sensor = Object.values(states).find((state) =>
                state.entity_id.startsWith(`sensor.${slug}_`) &&
                state.attributes?.UGNAS_part_category === 'Backup' &&
                String(state.attributes?.task_id ?? '') === taskId &&
                (
                  !protocol ||
                  String(state.attributes?.protocol ?? '') === protocol
                )
              );

              return sensor?.state === 'running'
                ? 'Stop the selected backup task?'
                : 'Start the selected backup task?';
            ]]]
        target:
          entity_id: |
            [[[
              const slug =
                states['select.ugreen_nas_lovelace_device_select']
                  ?.attributes?.selected_slug || 'ugreen_nas';

              const taskSelect =
                states[`select.${slug}_backup_task`];

              const taskId = String(
                taskSelect?.attributes?.selected_task_id ?? ''
              );
              const protocol = String(
                taskSelect?.attributes?.selected_protocol ?? ''
              );

              const sensor = Object.values(states).find((state) =>
                state.entity_id.startsWith(`sensor.${slug}_`) &&
                state.attributes?.UGNAS_part_category === 'Backup' &&
                String(state.attributes?.task_id ?? '') === taskId &&
                (
                  !protocol ||
                  String(state.attributes?.protocol ?? '') === protocol
                )
              );

              const action =
                sensor?.state === 'running'
                  ? 'stop'
                  : 'start';

              return `button.${slug}_backup_${action}`;
            ]]]
  backup_history:
    card:
      type: markdown
      content: |
        [[[
          const locale =
            hass.locale?.language ||
            navigator.language ||
            'en-US';

          const sampleDate = new Date(2001, 10, 22);

          const dateFormat = new Intl.DateTimeFormat(locale, {
            day: '2-digit',
            month: '2-digit',
          })
            .formatToParts(sampleDate)
            .map((part) => {
              if (part.type === 'day') {
                return '%d';
              }

              if (part.type === 'month') {
                return '%m';
              }

              return part.value;
            })
            .join('');

          const datetimeFormat = `${dateFormat} %H:%M`;

          return String.raw`
        {% set datetime_format = ${JSON.stringify(datetimeFormat)} %}

        {% macro backup_status(value) -%}
          {%- set status = value | string | lower -%}
          {%- if status in ['successful', 'success'] -%}
            <ins>success</ins>
          {%- elif status == 'running' -%}
            <mark>running</mark>
          {%- elif status in [
            'failed',
            'error',
            'aborted',
            'cancelled',
            'canceled',
            'stopped'
          ] -%}
            <del>{{ status }}</del>
          {%- else -%}
            <em>{{ status }}</em>
          {%- endif -%}
        {%- endmacro %}

        {%- set slug =
          state_attr(
            'select.ugreen_nas_lovelace_device_select',
            'selected_slug'
          ) or 'ugreen_nas'
        -%}

        {%- set task_select = 'select.' ~ slug ~ '_backup_task' -%}
        {%- set task_id = state_attr(task_select, 'selected_task_id') -%}
        {%- set protocol = state_attr(task_select, 'selected_protocol') -%}
        {%- set job = namespace(name=states(task_select)) -%}

        {%- for task in state_attr(task_select, 'available_tasks') or [] -%}
          {%- if
            task.get('task_id') | string == task_id | string and
            (
              protocol is none or
              task.get('protocol') | string == protocol | string
            )
          -%}
            {%- set job.name = task.get('name') -%}
          {%- endif -%}
        {%- endfor -%}

        {%- set selected = namespace(sensor=none) -%}

        {%- for item in states.sensor -%}
          {%- if
            item.attributes.get('UGNAS_device_id') == slug and
            item.attributes.get('UGNAS_part_category') == 'Backup' and
            item.attributes.get('task_id') | string == task_id | string and
            (
              protocol is none or
              item.attributes.get('protocol') | string == protocol | string
            )
          -%}
            {%- set selected.sensor = item -%}
          {%- endif -%}
        {%- endfor -%}

        {%- set table = namespace(rows=[
          '| Date / Time | Backup Task | Status |',
          '|:---:|:---|:---:|'
        ]) -%}

        {%- if selected.sensor is none -%}
          {%- set table.rows = table.rows + [
            '| -- | No backup task available | '
            ~ backup_status('unavailable') ~ ' |'
          ] -%}
        {%- else -%}
          {%- set history =
            selected.sensor.attributes.get('history', [])
          -%}
          {%- set running = selected.sensor.state == 'running' -%}
          {%- set history_limit = 4 if running else 5 -%}

          {%- if running -%}
            {%- set running_time =
              as_local(selected.sensor.last_changed)
            -%}
            {%- set table.rows = table.rows + [
              '| ' ~ running_time.strftime(datetime_format)
              ~ ' | ' ~ job.name
              ~ ' | ' ~ backup_status('running') ~ ' |'
            ] -%}
          {%- endif -%}

          {%- for run in history[:history_limit] -%}
            {%- set raw_time =
              run.get('finished')
              | default(run.get('started'), true)
            -%}
            {%- set run_time =
              as_local(as_datetime(raw_time))
              if raw_time
              else none
            -%}
            {%- set formatted_time =
              run_time.strftime(datetime_format)
              if run_time
              else '--'
            -%}
            {%- set table.rows = table.rows + [
              '| ' ~ formatted_time
              ~ ' | ' ~ job.name
              ~ ' | ' ~ backup_status(run.get('result')) ~ ' |'
            ] -%}
          {%- endfor -%}

          {%- if not running and history | count == 0 -%}
            {%- set table.rows = table.rows + [
              '| -- | ' ~ job.name
              ~ ' | ' ~ backup_status(selected.sensor.state) ~ ' |'
            ] -%}
          {%- endif -%}
        {%- endif -%}

        {{ table.rows | join('\n') }}
        `;
        ]]]
      card_mod:
        style:
          .: |
            ha-card {
              height: 13em;
              background: transparent;
              border: none;
              box-shadow: none;
              overflow: hidden;
              padding: 0;
            }

            ha-markdown {
              display: block;
              height: 100%;
              overflow-y: auto;
              overflow-x: hidden;
              scrollbar-width: thin;
            }
          ha-markdown $: |
            table {
              width: 100%;
              table-layout: fixed;
              border-collapse: collapse;
              margin: 0;
              font-size: 1.15vh;
              color: lightgrey;
            }

            th,
            td {
              height: 2em;
              padding: 0.25em 0.5em;
              border: 1px solid rgba(128, 128, 128, 0.35);
              white-space: nowrap;
              overflow: hidden;
              text-overflow: ellipsis;
            }

            th {
              position: sticky;
              top: 0;
              z-index: 1;
              background: #283235;
              color: white;
              font-weight: 500;
            }

            th:nth-child(1),
            td:nth-child(1) {
              width: 25%;
              text-align: center;
            }

            th:nth-child(2),
            td:nth-child(2) {
              width: 55%;
              text-align: left;
            }

            th:nth-child(3),
            td:nth-child(3) {
              width: 20%;
              text-align: center;
            }

            td:nth-child(3) ins {
              color: #4caf50;
              font-weight: 600;
              text-decoration: none;
            }

            td:nth-child(3) mark {
              color: #f2c94c;
              background: transparent;
              font-weight: 600;
            }

            td:nth-child(3) del {
              color: #ff5252;
              font-weight: 600;
              text-decoration: none;
            }

            td:nth-child(3) em {
              color: #f2c94c;
              font-weight: 600;
              font-style: normal;
            }


```

</details>

_Result - a backup control card:_

<a href="images/10/2026-08-01_new_backup_jobs.png">
  <img alt="Backup Control" src="images/10/2026-08-01_new_backup_jobs.png"/>
</a>

<br/>

---

<br/>

### 🛠️ The pre-made summary entities

<br/>

In case you want to build your own visualization for NAS components, it is recommended to use the `summary` entities that come with the integration:

<a href="images/05/summary_entities_overview.png">
  <img width="100%" alt="Fan mode buttons" src="images/05/summary_entities_overview.png"/>
</a>

Summary entities automatically collect all separate entities of a specific component and expose their states as own attributes at a single place. So, you don't have to filter and iterate over dozens of entities to collect all information about a specific component:

<a href="images/05/summary_entities_details.png">
  <img width="100%" alt="Fan mode buttons" src="images/05/summary_entities_details.png"/>
</a>

Any attribute will be updated immediately when the corresponding entity is updated. That makes accessing all information of a specific NAS component pretty easy, as everything is stored in one single place.

There are many Lovelace cards around that can make use of entity attributes, like e.g. `custom:auto-entities` or the `custom:button-card`.

<br/>

### 🛠️ Example: Using the summary entities

<br/>

Before we start, it is important to know that the entities of this integration always have some additional attributes, like e.g.:

- `UGNAS_global_id`: Always contains 'UGREEN NAS'. Used to identify all UGreen NAS entities in the system for filtering or sorting.
- `UGNAS_device_id`: Contains the NAS name this entity is for. Used to identify all entities of a specific NAS for filtering or sorting.
- `UGNAS_summary_entity_for`: Only available on summary entities. Contains the device category: Disk, Pool, Volume. Can also be used for filtering or sorting.

```yaml
type: custom:auto-entities
card:
  type: entities
  title: NAS Volumes
sort:
  method: attribute
  attribute: UGNAS_volume_index
filter:
  include:
    - attributes:
        UGNAS_summary_entity_for: Volume
```

This will automatically populate all NAS volumes, because only volume summary entities have a `UGNAS_summary_entity_for` attribute with the value `Volume`.

<a href="images/05/summary_example1.png">
  <img width="50%" alt="Example, step 1" src="images/05/summary_example1.png"/>
</a>

 If you click any of the volumes, the 'More info' dialogue will show up, and through the 'Detail' menu item of that dialogue you can lookup all states of a volume at once.

 In the next step, we will tell auto-entities to use button-cards for output:

<a href="images/05/summary_example2.png">
  <img width="50%" alt="Example, step 1" src="images/05/summary_example2.png"/>
</a>

```yaml
type: custom:auto-entities
card_param: cards
card:
  title: NAS Volumes
  type: grid
sort:
  method: attribute
  attribute: UGNAS_volume_index
filter:
  include:
    - attributes:
        UGNAS_summary_entity_for: Volume
      options:
        type: custom:button-card
        entity: this.entity_id
        show_state: true
        show_label: true
        tap_action:
          action: more-info
```

And finally let's do some magic to those button-cards by using additional information from the summary attributes and adding some basic styles:

<a href="images/05/summary_example3.png">
  <img width="50%" alt="Example, step 1" src="images/05/summary_example3.png"/>
</a>

<details>
<summary>Click here to show / hide the final card code - use the button to the right to copy</summary>

```yaml
type: custom:auto-entities
card_param: cards
card:
  type: grid
  columns: 2
sort:
  method: attribute
  attribute: volume_index
filter:
  include:
    - attributes:
        UGNAS_summary_entity_for: Volume
      options:
        type: custom:button-card
        entity: this.entity_id
        aspect_ratio: 1/0.9
        show_icon: false
        show_state: true
        show_label: true
        tap_action:
          action: more-info
        name: |
          [[[
            return entity.attributes.Label.toUpperCase();
          ]]]
        state_display: |
          [[[
            const a = entity.attributes;
            return `${a['Used Size']} of ${a['Total Size']}`;
          ]]]
        label: |
          [[[
            return entity.attributes.Filesystem.toUpperCase();
          ]]]
        custom_fields:
          gauge: |
            [[[
              const used = parseFloat(entity?.attributes['Used Size (raw)']) ?? 0;
              const total = parseFloat(entity?.attributes['Total Size (raw)']) ?? 1;
              let percent = Math.round(used * 100 / total);

              const gaugeColor =
                percent > 90 ? 'red' :
                percent > 75 ? 'yellow' :
                'green';

              return `
                <div style="
                  width: 7em; height: 7em; border-radius: 50%;
                  position: relative; margin-right: 10px;
                  background: conic-gradient(
                    ${gaugeColor} 0 ${percent}%,
                    rgba(0,0,0,0.10) ${percent}% 100%
                  );
                ">
                  <div style="
                    position: absolute; inset: 20px; border-radius: 50%;
                    background: var(--card-background-color);
                  "></div>
                  <div style="
                    position: absolute; inset: 0; display: grid;
                    place-items: center; font-weight: 600; font-size: 12px;
                    color: var(--primary-text-color);
                  ">
                    ${percent}%
                  </div>
                </div>`;
            ]]]
        styles:
          card:
            - background-color: |
                [[[
                  if (entity.state === 'Normal') return 'rgba(0, 128, 0, 0.25)';
                  if (entity.state === 'Warning') return 'rgba(255, 165, 0, 0.25)';
                  return 'rgba(178, 34, 34, 0.25)';
                ]]]
          name:
            - font-weight: 600
          state:
            - font-size: 0.7em
          label:
            - font-size: 0.7em
```
</details>

This card:
- auto-populates all known volumes from any UGreen NAS in a 2-column table,
- displays general information on each volume,
- turns yellow (warning) or red (defect) in case of volume errors,
- shows used space by default by using a green, yellow (>75%) or red (>90%) gauge.

Building the same card from individual entities instead of summary entities would require much more code and many more references, while also being less flexible when entity names change or additional NAS devices are added.

Easy, isn't it?