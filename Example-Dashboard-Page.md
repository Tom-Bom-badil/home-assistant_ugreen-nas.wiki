This is a Lovelace example page on how to utilize the sensors of the UGreen NAS integration.
It is not in it's final stage yet; more features are planned, so work is still in progress, and major changes to it will happen.
<br/><br/>
<img alt="image1" src="https://github.com/user-attachments/assets/21e6814a-c287-40d9-b6ed-1264e9b994d1" />
<br/><br/>


## 👉 Preparations

Please make sure you have the following add-on's ready before proceeding - all of them are well-known, wide-spread and available on HACS:

- ✅ the famous [button-card](https://github.com/custom-cards/button-card) by Rom Rider (which I am using in all my projects),
- ✅ the wonderful [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) card by Thomas Loven,
- ✅ the mighty [card-mod](https://github.com/thomasloven/lovelace-card-mod) by Thomas Loven (also a default in all my projects),
- ✅ and the easy-to-use [mini-graph](https://github.com/kalkih/mini-graph-card) card by Karl Kihlström.
<br/><br/>

## 📝 Installation step 1: The button-card template

_**Caution: Make sure to paste the code carefully to the right place, or you risk breaking your dashboard (no kidding)!**_<br/>
_**The good news: HA checks code before saving, so it's unlikely you can really break it, but error messages are still annoying.**_

**Step-by-step:**
- ✅ navigate to the dashboard where your new page is supposed to appear
- ✅ click the pencil symbol top-right of the screen to switch to edit mode
- ✅ now click the three dots (also top-right)
- ✅ choose to edit the configuration RAW  `{}` to bring up the editor
- ✅ click below to show the code - copy it by using the icon on the right-hand side

<details>
<summary>Click here to show / hide the template code</summary>

```yaml
button_card_templates:
  ugreen_nas_template:
    name: |
      [[[ 
        return entity && entity.attributes && entity.attributes.friendly_name
          ? entity.attributes.friendly_name.replace(/^UGREEN NAS /, "")
          : entity.entity_id;
      ]]]
    show_icon: false
    show_state: true
    show_name: true
    tap_action:
      action: more-info
    styles:
      card:
        - background-color: |
            [[[
              const type = entity.attributes.UGNAS_part_category || '';
              switch (type) {
                case 'Device':
                  return '#B8860B';
                case 'Hardware':
                  return '#4682B4';
                case 'Status':
                  return '#556B2F';
                case 'Network':
                  return '#008080';
                case 'Disks':
                  return '#2E8B57';
                case 'Pools':
                  return '#483D8B';
                case 'Volumes':
                  return '#2F4F4F';
                case 'USB':
                  return '#468499';
                case 'UPS':
                  return '#468499';
                case 'Summary':
                  return '#5DADE2';
                case 'Cache':
                  return '#708090';
                default:
                  return '#8B0000';
              }
            ]]]
        - border-radius: 10px
        - min-height: 13vh
        - height: 13vh
        - padding: 0px
        - display: grid
        - grid-template-rows: auto 1fr auto
        - grid-template-columns: 1fr
        - position: relative
        - overflow: hidden
      name:
        - font-size: 0.8em
        - color: white
        - z-index: 2
        - justify-self: stretch
        - align-self: start
        - width: 100%
        - background-color: rgba(0, 0, 0, 0.2)
        - padding: 0.2em 0.8em
        - box-sizing: border-box
        - text-align: left
        - margin-top: 0px
      state:
        - display: grid
        - place-items: center
        - text-align: center
        - color: white
        - font-size: 1.2em
        - font-weight: bold
        - z-index: 2
        - white-space: normal
        - word-break: break-word
        - overflow-wrap: break-word
        - margin-top: '-1.75vh'
        - width: 100%
        - padding: 0 4px
        - height: 7vh
        - overflow: hidden
        - text-overflow: ellipsis
        - '-webkit-line-clamp': 2
        - '-webkit-box-orient': vertical
        - font-size: |
            [[[
              const len = entity.state.length;
              if (len <= 6) return '2em';
              if (len <= 10) return '1.5em';
              if (len <= 20) return '1em';
              return '0.8em';
            ]]]
      custom_fields:
        icon_bg:
          - position: absolute
          - top: 10px
          - right: 0px
          - width: 6em
          - opacity: 0.15
          - z-index: 1
        footer:
          - background-color: rgba(0, 0, 0, 0.2)
          - color: white
          - font-size: 0.8em
          - display: grid
          - grid-template-columns: 1fr auto
          - align-items: center
          - padding: 0 0.8em
          - height: 1.5em
          - width: 100%
          - box-sizing: border-box
          - z-index: 2
          - position: absolute
          - bottom: 0
          - left: 0
    custom_fields:
      icon_bg: |
        [[[ 
          const stateObj = entity;
          const icon = stateObj && stateObj.attributes && stateObj.attributes.icon 
            ? stateObj.attributes.icon 
            : 'mdi:help-circle';
          return `
            <ha-icon
              icon="${icon}"
              style="height: 100%; width: auto; color: white;">
            </ha-icon>
          `;
        ]]]
      footer: |
        [[[ 
          if (entity && entity.last_changed) {
            const date = new Date(entity.last_changed);
            return `
              <div style="display: contents;">
                <span style="justify-self: start; padding-top: 2px;">
                  ${entity.attributes.UGNAS_part_category || ''}
                </span>
                <span style="justify-self: end; padding-top: 2px;">
                  ${date.toLocaleString('de-DE', { 
                    day: '2-digit', month: '2-digit',
                    hour: '2-digit', minute: '2-digit'
                  })}
                </span>
              </div>
            `;
          } else {
            return `
              <div style="display: contents;">
                <span style="justify-self: start; padding-top: 2px;"></span>
                <ha-icon icon="mdi:arrow-right" style="justify-self: end; width:1em; height:1em;"></ha-icon>
              </div>
            `;
          }
        ]]]
```
</details>

- ✅ make a new, empty line 1 in the HA editor by pressing Enter, then paste the code there<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;👉 CAUTION!!! If you already have already copied other button_card_templates before,<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;you need to merge the code with existing `button_card_templates:`!<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;👉 CAUTION!!! Some people with a single-page dashboard reported that they had to <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put the code at the end of the YAML instead into line 1.<br/>
- ✅ click 'Save' and close the editor (if nothing obvious is happening, you have done it right)

_Example screenshot of the editor - the template has to go exactly here:_
<img alt="image2" src="https://github.com/user-attachments/assets/52dc73e0-cdbc-4b0e-a10a-d4a28e54c645" />
<br/><br/>

## 📝 Installation step 2: The filter entity

To be able to filter, you will need an input_text entity. Please add it to your `configuration.yaml` (in most cases), or to the dedicated file you made for your text inputs by using an `!include` statement.

This example shows how to do it in `configuration.yaml`:

```yaml
input_text:
  filter_text:
    name: Filter text
    initial: ""
```

Now restart HA to load that entity and have it available.
<br/><br/>

## 🚀 Installation step 3: The dashboard page

**Step-by-step:**
- ✅ navigate to the dashboard where you copy/pasted the template before
- ✅ click the pencil top-right for edit mode
- ✅ click '+' to add a view - DONT EDIT ANYTHING!
- ✅ click the three-dots menu in this window and choose YAML editing
- ✅ delete the automatically created line and copy/paste the code below

<details>
<summary>Click here to show / hide the page code</summary>

```yaml
title: UGreen NAS
path: ugreen-nas
type: sections
max_columns: 3
header:
  card:
    type: markdown
    text_only: true
    content: " "
cards: []
sections:
  - type: grid
    cards:
      - type: heading
        heading: Overview
        heading_style: title
        badges:
          - type: entity
            entity: sensor.ugreen_nas_nas_model
          - type: entity
            entity: sensor.ugreen_nas_nas_ugos_version
        card_mod:
          style: |
            ha-card {
              background: transparent;
            }
            ha-card .content.title p,
            ha-card .content.subtitle p {
              margin: 0;
              font-size: 4vh;
              color: white;
            }
      - type: horizontal-stack
        cards:
          - type: custom:mini-graph-card
            hours_to_show: 24
            points_per_hour: 10
            animate: true
            hour24: true
            height: 150
            entities:
              - sensor.ugreen_nas_cpu_usage
            icon: mdi:chip
            decimals: 0
            state_adaptive_color: true
            show_state: true
            name: CPU Load
            line_color: "#00ff26"
            line_width: 7
            color_thresholds:
              - value: 20
                color: "#00ff26"
              - value: 50
                color: "#ddff00"
              - value: 60
                color: "#ff8c00"
              - value: 80
                color: "#ff5900"
              - value: 90
                color: "#ff0000"
            show:
              extrema: true
              name_adaptive_color: true
              icon_adaptive_color: true
            card_mod:
              style: |
                ha-card { 
                  background: transparent;
                }  
          - type: custom:mini-graph-card
            hours_to_show: 24
            points_per_hour: 10
            animate: true
            hour24: true
            height: 150
            entities:
              - sensor.ugreen_nas_cpu_temperature
            state_adaptive_color: true
            show_state: true
            name: CPU Temp
            line_color: "#00ff26"
            line_width: 7
            color_thresholds:
              - value: 20
                color: "#00ff26"
              - value: 50
                color: "#ddff00"
              - value: 60
                color: "#ff8c00"
              - value: 80
                color: "#ff5900"
              - value: 90
                color: "#ff0000"
            show:
              extrema: true
              name_adaptive_color: true
              icon_adaptive_color: true
            card_mod:
              style: |
                ha-card { 
                  background: transparent;
                }  
          - name: RAM Load
            type: custom:mini-graph-card
            hours_to_show: 24
            points_per_hour: 10
            animate: true
            hour24: true
            height: 150
            entities:
              - sensor.ugreen_nas_ram_usage
            decimals: 0
            icon: mdi:memory
            state_adaptive_color: true
            show_state: true
            line_color: "#00ff26"
            line_width: 7
            color_thresholds:
              - value: 20
                color: "#00ff26"
              - value: 50
                color: "#ddff00"
              - value: 60
                color: "#ff8c00"
              - value: 80
                color: "#ff5900"
              - value: 90
                color: "#ff0000"
            show:
              extrema: true
              name_adaptive_color: true
              icon_adaptive_color: true
            card_mod:
              style: |
                ha-card { 
                  background: transparent;
                }  
      - type: picture-elements
        elements:
          - type: state-label
            style:
              left: 50%
              top: 80%
              color: white
            entity: sensor.ugreen_nas_system_message
          - type: state-label
            style:
              left: 50%
              top: 84%
              color: white
            entity: sensor.ugreen_nas_temperature_message
        image: /local/images/ugreen_dxp.png
        grid_options:
          columns: full
  - type: grid
    column_span: 2
    cards:
      - type: heading
        heading: Details
        heading_style: title
        grid_options:
          columns: 18
          rows: 1
        badges:
          - type: entity
            show_state: true
            show_icon: true
            entity: sensor.ugreen_nas_cpu_model
          - type: entity
            entity: sensor.ugreen_nas_cpu_cores
          - type: entity
            entity: sensor.ugreen_nas_cpu_threads
          - type: entity
            entity: sensor.ugreen_nas_cpu_speed
          - type: entity
            entity: sensor.ugreen_nas_ram_total_size
        card_mod:
          style: |
            ha-card {
              background: transparent;
            }
            ha-card .content.title p,
            ha-card .content.subtitle p {
              margin: 0;
              font-size: 4vh;
              color: white;
            }
      - type: custom:button-card
        entity: none
        show_icon: false
        show_name: false
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: "\"left right\""
            - grid-template-columns: 1fr 3vh
            - grid-template-rows: 5vh
        custom_fields:
          left:
            card:
              type: entities
              entities:
                - entity: input_text.filter_text
                  icon: mdi:filter-variant
              card_mod:
                style: |
                  ha-card {
                    background: transparent;
                    border-style: none;
                    max-height: 5vh !important;
                    overflow: hidden;
                  }
                  #states {
                    padding: 0;
                    margin: 0;
                  }
                  hui-text-entity-row {
                    display: flex;
                    align-items: center;
                    height: 3vh;
                  }
                  ha-icon {
                  }
                  paper-input, paper-input input {
                    color: white !important;
                    font-size: 2vh !important;
                  }
          right:
            card:
              type: custom:button-card
              entity: input_text.filter_text
              icon: mdi:close-circle
              tap_action:
                action: call-service
                service: input_text.set_value
                service_data:
                  entity_id: input_text.filter_text
                  value: ""
              show_state: false
              show_name: false
              styles:
                card:
                  - background: transparent
                  - box-shadow: none
                  - border: none
                  - padding: 0
                  - margin: 0
                  - width: 3vh
                  - height: 3vh
                  - border-radius: 50%
                icon:
                  - color: white
                  - width: 100%
                  - height: 100%
        grid_options:
          rows: 1
          columns: 6
      - type: custom:auto-entities
        show_empty: false
        card_param: cards
        card:
          type: grid
          columns: 4
          square: false
        grid_options:
          columns: full
        sort:
          method: attribute
          attribute: UGNAS_global_disk_number
        filter:
          include:
            - attributes:
                UGNAS_summary_entity_for: Disk
              options:
                type: custom:button-card
                entity: this.entity_id
                show_icon: true
                show_name: true
                show_state: true
                show_label: false
                tap_action:
                  action: more-info
                name: |
                  [[[ return entity.attributes.Slot; ]]]
                label: |
                  [[[ return 'just a dummy placeholder'; ]]]
                icon: |
                  [[[
                    const disktype = entity.attributes.Type;
                    if (disktype == "SSD") return 'mdi:mirror-rectangle';
                    if (disktype == "M.2") return 'mdi:chip';
                    return 'mdi:harddisk';
                  ]]]
                state_display: |
                  [[[
                    return entity.attributes.Size + ' • ' +
                    entity.attributes.Temperature;
                  ]]]
                styles:
                  card:
                    - background-color: |
                        [[[
                          /* remove comment below for colorizing entire card */
                          /* if (entity.state == 'Normal') return 'rgba(0, 128, 0, 0.25)'
                          else return 'rgba(178, 34, 34, 0.25)'; */
                          return 'transparent';
                        ]]]
                    - border-radius: 12px
                    - padding: 8px
                    - height: 90px
                  icon:
                    - color: |
                        [[[
                          if (entity.state == 'Normal') return 'rgba(0, 128, 0)'
                          else return 'var(--error-color, #f44336)';
                        ]]]
                  name:
                    - font-weight: 600
                  state:
                    - font-size: 0.7em
                    - opacity: 0.9
                  label:
                    - opacity: 0.7
                    - font-size: 0.85em
            - attributes:
                UGNAS_summary_entity_for: Cache Disk
              options:
                type: custom:button-card
                entity: this.entity_id
                show_icon: true
                show_name: true
                show_state: true
                show_label: false
                tap_action:
                  action: more-info
                name: |
                  [[[ return entity.attributes.Slot; ]]]
                label: |
                  [[[ return 'just a dummy placeholder'; ]]]
                icon: |
                  [[[
                    const disktype = entity.attributes.Type;
                    if (disktype == "SSD") return 'mdi:mirror-rectangle';
                    if (disktype == "M.2") return 'mdi:chip';
                    return 'mdi:harddisk';
                  ]]]
                state_display: |
                  [[[
                    return entity.attributes.Size + ' • ' +
                    entity.attributes.Temperature;
                  ]]]
                styles:
                  card:
                    - background-color: |
                        [[[
                          /* remove comment below for colorizing entire card */
                          /* if (entity.state == 'Normal') return 'rgba(0, 128, 0, 0.25)'
                          else return 'rgba(178, 34, 34, 0.25)'; */
                          return 'transparent';
                        ]]]
                    - border-radius: 12px
                    - padding: 8px
                    - height: 90px
                  icon:
                    - color: |
                        [[[
                          if (entity.state == 'Normal') return 'rgba(0, 128, 0)'
                          else return 'var(--error-color, #f44336)';
                        ]]]
                  name:
                    - font-weight: 600
                  state:
                    - font-size: 0.7em
                    - opacity: 0.9
                  label:
                    - opacity: 0.7
                    - font-size: 0.85em
      - type: custom:auto-entities
        show_empty: true
        card_param: cards
        card:
          type: grid
          columns: 2
          square: false
        sort:
          method: attribute
          attribute: pool_index
        filter:
          include:
            - attributes:
                UGNAS_summary_entity_for: Pool
              options:
                type: custom:button-card
                entity: this.entity_id
                show_icon: true
                show_name: true
                show_state: true
                show_label: true
                tap_action:
                  action: more-info
                label: |
                  [[[
                    const a = entity?.attributes?.['Available Size'];
                    return '➠ ' + (a ?? '—');
                  ]]]
                icon: |
                  [[[ return 'mdi:database'; ]]]
                state_display: |
                  [[[
                    const used  = entity?.attributes?.['Used Size'] ?? '—';
                    const disks = entity?.attributes?.['Disk Count'] ?? '—';
                    return `${used} on ${disks} Disks`;
                  ]]]
                name: |
                  [[[
                    const n = entity?.attributes?.Name ?? entity?.attributes?.Label ?? entity?.name ?? 'POOL';
                    const lvl = entity?.attributes?.Level ?? entity?.attributes?.Raid ?? '';
                    const name = String(n).toUpperCase();
                    const level = String(lvl || '').toUpperCase();
                    return level ? `${name} • ${level}` : name;
                  ]]]
                size: 50px
                styles:
                  grid:
                    - grid-template-areas: "'i n' 'i s' 'i l'"
                    - grid-template-columns: 50px 1fr
                    - grid-template-rows: auto
                  card:
                    - height: 90px
                    - overflow: hidden
                    - border-radius: 12px
                    - background-color: transparent
                  img_cell:
                    - margin-left: 10px
                  name:
                    - font-weight: 600
                    - white-space: nowrap
                    - overflow: hidden
                    - text-overflow: ellipsis
                  state:
                    - font-size: 0.7em
                    - opacity: 0.95
                    - overflow: hidden
                    - text-overflow: ellipsis
                  label:
                    - opacity: 0.85
                    - margin-top: "-6px"
                    - font-size: 1em
                    - white-space: nowrap
                    - overflow: hidden
                    - text-overflow: ellipsis
                  icon:
                    - color: |
                        [[[ return entity.state === "Normal"
                            ? "rgba(0,128,0)"
                            : "var(--error-color,#f44336)";
                        ]]]
      - type: custom:auto-entities
        show_empty: true
        card_param: cards
        card:
          type: grid
          columns: 2
          square: false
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
                show_icon: false
                show_name: true
                show_state: true
                show_label: true
                tap_action:
                  action: more-info
                name: |
                  [[[
                    return entity.attributes.Label + " • " + entity.attributes.Filesystem;
                  ]]]
                label: |
                  [[[
                    return '➠ ' + entity?.attributes?.['Available Size'];
                  ]]]
                state_display: |
                  [[[
                    const attribs = entity?.attributes || {};
                    const pool = attribs.UGNAS_pool_index;
                    const vol = attribs.UGNAS_volume_index;
                    const base = `sensor.ugreen_nas_pool_${pool}_volume_${vol}`;
                    const used  = Number(hass.states[`${base}_used_size_raw` ]?.state);
                    const total = Number(hass.states[`${base}_total_size_raw`]?.state);
                    const percent = Math.round((used*100)/total);
                    return `<small>
                            ${attribs['Used Size']} of
                            ${attribs['Total Size']}
                            (${percent}%)
                            </small>`;
                  ]]]
                styles:
                  card:
                    - height: 90px
                    - border-radius: 12px
                    - background-color: transparent
                    - box-shadow: none
                    - background: |
                        [[[
                          const attribs   = entity?.attributes || {};
                          const pool  = attribs.UGNAS_pool_index;
                          const vol  = attribs.UGNAS_volume_index;
                          const base = `sensor.ugreen_nas_pool_${pool}_volume_${vol}`;
                          const used  = Number(hass.states[`${base}_used_size_raw` ]?.state);
                          const total = Number(hass.states[`${base}_total_size_raw`]?.state);
                          const percent = Math.round((used*100)/total);

                          // Main color
                          let rgb = '0,128,0';                        // green
                          if (percent >= 90)      rgb = '178,34,34';  // red
                          else if (percent >= 75) rgb = '255,165,0';  // orange
                          else if (percent >= 66) rgb = '204,204,0';  // yellow

                          // Only draw main color to percentage used, rest transparent
                          return `linear-gradient(to right,
                                   rgba(${rgb},1) 0%,
                                   rgba(${rgb},1) ${percent}%,
                                   rgba(${rgb},0) ${percent}%,
                                   rgba(${rgb},0) 100%)`;
                        ]]]
                  name:
                    - font-size: 1em
                    - font-weight: 600
                    - white-space: nowrap
                    - overflow: hidden
                    - text-overflow: ellipsis
                  state:
                    - font-size: 0.9em
                    - opacity: 0.8
                    - white-space: nowrap
                    - overflow: hidden
                    - text-overflow: ellipsis
                  label:
                    - font-size: 1em
                    - font-weight: 600
                    - white-space: nowrap
                    - overflow: hidden
                    - text-overflow: ellipsis
      - type: custom:button-card
        entity: none
        card_mod:
          style: |
            ha-card {
              width: 100% !important;
              background: transparent;
              overflow: hidden;
              padding: 0px !important;

            }
        grid:
          - grid-template-areas: ugreen-entities
        grid_options:
          columns: 24
        styles:
          custom_fields:
            ugreen-entities:
              - height: 55vh
              - max-height: 55vh
              - overflow-y: auto
              - margin: 0
              - background-color: transparent
        custom_fields:
          ugreen-entities:
            card:
              type: custom:auto-entities
              card:
                type: grid
                columns: 5
                square: false
              card_param: cards
              filter:
                include: |
                  [[[
                    const search = states['input_text.filter_text'].state.toLowerCase();
                    return Object.values(states)
                      .filter(e => e.entity_id.startsWith('sensor.ugreen_nas'))
                      .filter(e => search === '' || (e.attributes.friendly_name || '').toLowerCase().includes(search))
                      .filter(e => !e.entity_id.endsWith('_raw'))
                      .map(e => ({
                        entity: e.entity_id,
                        type: 'custom:button-card',
                        template: 'ugreen_nas_template'
                      }));
                  ]]]
              sort:
                method: attribute
                attribute: UGNAS_part_category
              grid_options:
                columns: 24
                rows: auto
```
</details>

- ✅ save and close the window
- ✅ Done - enjoy your new page!

_Example screens of page creation (unfortunately available in German language only)_

<img width="30%" alt="image6" src="https://github.com/user-attachments/assets/9f90f730-4353-43f4-a0bb-981492fd626f" />&nbsp;&nbsp;&nbsp;&nbsp;<img width="30%" alt="image7" src="https://github.com/user-attachments/assets/863b70c2-34ae-4fb1-9dfc-7c2f04a33adc" /><br/><br/>

## 🚀 Optional step 4: Customizing the cards

The current card layout is aligned to a NAS with 4 disks, 2 pools and 2 volumes:
<br/>
<img width="100%" alt="image10" src="https://github.com/user-attachments/assets/3e90dbd0-168a-47ba-afce-8f5f6734e90c" />
<br/><br/>
The number of items is automatically detected. For each item, a column with an 'inner' card 1..n is created inside the 'outer' cards A..C:
<br/>
<img width="100%" alt="image9" src="https://github.com/user-attachments/assets/ff8dfa1f-9a5b-4272-ba0d-9cfccbc0af58" />
<br/><br/>
However, due to HA's fixed column layout, any additional cards will be put into new item rows, making the overall layout taller. Less items will also keep the current column layout, resulting in free space on the dashboard. If you want to adjust this behaviour, or even want to use the cards on your own dashboard page, it is important to understand where you can modify the layout:
<br/>
- To adjust the overall width of the 'outer' cards A, B and C, go to edit mode on the dashboard, edit the card and change the overall width to your liking. The width of the 'inner' cards will be auto-adjusted.<br/><br/><img width="30%" alt="image7" src="https://github.com/user-attachments/assets/dc43abb6-c5b2-4366-ab3a-2a3b32a99a26" /><br/><br/>
- To adjust the number of columns 1..n displayed inside each outer card A..C, switch to edit mode, go to the page YAML and adjust the number of columns to your liking:<br/><br/><img width="30%" alt="image11" src="https://github.com/user-attachments/assets/5aecaf0e-c23c-43a2-9de6-7993c222b9f9" /><br/><br/>_Example: Change it to `6` for a DXP6800 with 6 HDDs, or to `8` for a DXP6800 with 6 HDDs + 2 NVMe._<br/><br/>

## 📌 Roadmap / Future improvements

- **💯 Feature:** Page is not yet fully responsive on mobile phones (Status: Planned for implementation. The top areas are fine, but the big card area needs some adjustment of formatting based on detected viewport (2 columns on mobile devices, 5 on PC HD screens)).<br/>
<img width="30%" alt="image8" src="https://github.com/user-attachments/assets/f9f964e2-0d8f-4190-8cc8-6d1bf7eecdd2" />&nbsp;&nbsp;&nbsp;&nbsp;<img width="30%" alt="image7" src="https://github.com/user-attachments/assets/56856170-ef04-41f2-ba7e-ce4d74df854f" /><br/><br/>
- **✅ Feature:** Disks statuses and temperatures not yet implemented as separate card (Status: Planned for implementation. There will be an auto-entity element, replacing the top right text with a list disc-by-disc with colorized status icon + text + current temperature).<br/><br/>
- **✅ Feature:** Picture to be replaced with picture-elements card (Status: Planned for implementation. This will allow for moving the current status texts top-right onto the picture, making room for above disks status card).<br/><br/>
- **💯 Design:** Card colors still to be 'optimized' - I picked the first colors that came into my mind when grouping the cards by new attribute `nas_part_category`.<br/><br/>
- **💯 Design/Feature:** From it's beginning I was closely monitoring the development of [Benjamin's Gauge Card Pro](https://github.com/benjamin-dcs/gauge-card-pro) for some of my other projects. This card will provides a real gradient in gauges, plus the possibility to display additional information. It's tempting me to utilize it within this project; however, this would one more dependency to be installed.<br/><br/>
- **💯 Design:** In the end, all current elements would need a final polishing, and probably also code optimization. Help is always appreciated - any takers / volunteers? ;)
