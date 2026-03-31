<br/>

> Edit for v2026.03.1: Please make sure you follow the procedure again and replace the existing code, as the new features require also a dashboard update. The code sections in here already hold the updated dashboard code.


<br/>
This is a Lovelace example page on how to utilize the sensors of the UGreen NAS integration.
It is not in it's final stage yet; more features are planned, so work is still in progress, and major changes to it will happen.
<br/><br/>
<img alt="image1" src="https://github.com/user-attachments/assets/6e0eec11-e2a2-43f3-bd27-e9587ead0035" />
<br/><br/>
Unfortunately, there is no way to bring forward changes to this dashboard to you automatically by using HACS, so you will have to keep the code updated manually after integration updates. I will try to make this as easy as possible for you - most easy way is to just go through all copy/paste steps again and simply replace your existing code with the new one on this page (takes 5-10 minutes).
<br/><br/>

## 👉 Only if you are updating from a previous version of the dashboard

The below instructions are for newcomers who do not have a UGreen Dashboard page yet. In case you are updating from a previous dashboard code version, make sure you are replacing what is already there, ignore the 'do not delete' warnings below, keep insertion levels:
- replace the `button_card_templates:` code in the dashboard YAML,
- replace the entire page code in the specific view's ('page') YAML.
- Done!
<br/><br/>

## 👉 Preparations

Please make sure you have the following dashboard add-on's ready before proceeding. All of them are well-known, wide-spread and available through HACS - no 'experimental latest fancy staff' amongst it:

- ✅ the famous [button-card](https://github.com/custom-cards/button-card) by Rom Rider (which I am using in all my projects),
- ✅ the wonderful [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) card by Thomas Loven,
- ✅ the mighty [card-mod](https://github.com/thomasloven/lovelace-card-mod) by Thomas Loven (also a default in all my projects),
- ✅ and the easy-to-use [mini-graph](https://github.com/kalkih/mini-graph-card) card by Karl Kihlström.
<br/><br/>

## 📝 Installation step 1: The button-card template

_**Caution: Make sure to paste the code carefully to the right place, or you risk breaking your dashboard (no kidding)!**_<br/>
_**The good news: HA checks code before saving, so it's unlikely you can really break it, but error messages are still annoying.**_<br/>
<br/>
_**Description of this step:**_ We are adding templates for the button-cards into the central dashboard YAML, so we have _ONE_ code for all cards.<br/>
_**Important to know**_: In this step, do _NOT_ replace the existing YAML (unless you are updating an existing UGreen dashboard, then replace the code). In case of a new dashboard, keep what is already there and amend the code at the top or bottom (deleting or modifying the existing code will throw an error upon saving).<br/>
<br/>
**Step-by-step:**
- ✅ navigate to the dashboard where your new page is supposed to appear
- ✅ click the pencil symbol top-right of the screen to switch to edit mode
- ✅ now click the three dots (also top-right)
- ✅ choose to edit the configuration RAW  `{}` to bring up the editor
- ✅ click below to show the code for copy/paste ↓

<details>
<summary>Click here to show / hide the template code - use the button to the right to copy</summary>

```yaml
button_card_templates:
  ugreen_nas_template:
    name: |
      [[[
        const friendly =
          entity?.attributes?.friendly_name || entity?.entity_id || '';
        const selectedNas =
          states['select.ugreen_nas_lovelace_device_select']?.state || '';
        if (selectedNas && friendly.startsWith(selectedNas + ' ')) {
          return friendly.slice(selectedNas.length + 1);
        }
        if (friendly.startsWith('UGREEN NAS ')) {
          return friendly.slice('UGREEN NAS '.length);
        }
        return friendly;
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;👉 CAUTION!!! Unless updating, make sure to not overwrite the existing code lines,
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(particularly the 'views:' section), or you will get an error on saving.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;👉 CAUTION!!! Some people with a single-page dashboard reported that they had to <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put the code at the end of the YAML instead into line 1.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;👉 CAUTION!!! If you already have already copied button_card_templates for other projects before,<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;you need to merge the code with existing `button_card_templates:`!<br/>
- ✅ click 'Save' and close the editor (if nothing obvious is happening, you have done it right)

_Example screenshot of the editor - the template has to go exactly here:_
<img alt="image2" src="https://github.com/user-attachments/assets/52dc73e0-cdbc-4b0e-a10a-d4a28e54c645" />

Just for double-checking: You RAW YAML should at least have the follwoing two sections `button_card_templates:` and `views:`. Do _NOT_ replace the whole dashboard YAML - just insert the `button_card_templates` on the top or bottom of the existing code:

```yaml
button_card_templates:
  ugreen_nas_template:
    ... the template code ...
views:
  - title: Your_page_title
    cards: []
    ... the view/page code(s) ...
```
<br/><br/>

## 🚀 Installation step 2: The dashboard page

_**Description of this step:**_ We are adding a new page ('view'), then replacing it's entire YAML with our own code.<br/>
_**Important to know**_: Yes - in this step we _WANT_ to replace every single line of code that is already there (the opposite of the step above).<br/>

**Step-by-step:**
- ✅ navigate to the dashboard where you copy/pasted the template before
- ✅ click the pencil top-right for edit mode
- ✅ click '+' to add a view - DONT EDIT ANYTHING!
- ✅ click the three-dots menu in this window and choose YAML editing
- ✅ delete the automatically created line and copy/paste
- ✅ click below ↓ to show the code; paste it into HA's YAML field

<details>
<summary>Click here to show / hide the page code - use the button to the right to copy</summary>

```yaml
title: UGreen NAS
path: ugreen-nas
type: sections
max_columns: 3
top_margin: false
background:
  opacity: 100
  alignment: center
  size: cover
  repeat: no-repeat
  attachment: fixed
  image:
    media_content_id: /local/community/ugreen/page_background.png
    media_content_type: image/png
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
        grid_options:
          columns: 6
          rows: 1
      - type: entities
        entities:
          - entity: select.ugreen_nas_lovelace_device_select
            name: " "
            icon: mdi:nas
            card_mod:
              style:
                .: |
                  :host {
                    display: block;
                    border: none !important;
                    box-shadow: none !important;
                    --icon-primary-color: white;
                  }
                ha-select $ ha-picker-field $ ha-combo-box-item $: |
                  button#item,
                  .list-item,
                  md-item {
                    min-height: 3vh !important;
                    height: 3vh !important;
                    padding-top: 0 !important;
                    padding-bottom: 0 !important;
                    background: transparent !important;
                    border: none !important;
                    box-shadow: none !important;
                    outline: none !important;
                  }
                  "hui-generic-entity-row $": |
                    .row {
                      width: 100%;
                    }
        card_mod:
          style: |
            ha-card {
              background: transparent;
              border-style: none;
              max-height: 5vh !important;
              overflow: hidden;
              padding-top: 5px;
            }
            #states {
              padding-top: 0 !important;
              padding-bottom: 0 !important;
              padding-right: 0px;
            }
        grid_options:
          rows: 1
          columns: 6
      - type: custom:button-card
        grid_options:
          columns: 12
          rows: 4
        entity: none
        tap_action:
          action: none
        hold_action:
          action: none
        double_tap_action:
          action: none
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: "\"plots\""
            - grid-template-columns: 1fr
            - grid-template-rows: 100%
        custom_fields:
          plots:
            card:
              type: horizontal-stack
              cards:
                - type: custom:mini-graph-card
                  hours_to_show: 24
                  points_per_hour: 10
                  min_bound_range: 10
                  animate: true
                  hour24: true
                  height: 250
                  entities:
                    - entity: |
                        [[[
                          const slug =
                            states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || 'ugreen_nas';
                          return `sensor.${slug}_cpu_usage`;
                        ]]]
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
                        --ha-card-border-radius: 10px;
                      }
                - type: custom:mini-graph-card
                  hours_to_show: 24
                  points_per_hour: 10
                  min_bound_range: 20
                  animate: true
                  hour24: true
                  height: 250
                  entities:
                    - entity: |
                        [[[
                          const slug =
                            states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || 'ugreen_nas';
                          return `sensor.${slug}_cpu_temperature`;
                        ]]]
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
                        --ha-card-border-radius: 10px;
                      }
                - type: custom:mini-graph-card
                  name: RAM Load
                  hours_to_show: 24
                  points_per_hour: 10
                  min_bound_range: 50
                  animate: true
                  hour24: true
                  height: 250
                  entities:
                    - entity: |
                        [[[
                          const slug =
                            states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || 'ugreen_nas';
                          return `sensor.${slug}_ram_usage`;
                        ]]]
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
                        --ha-card-border-radius: 10px;
                      }
      - type: picture-elements
        image: /local/community/ugreen/1px_transparent.png
        card_mod:
          style: |
            ha-card {
              border: 0;
              margin-top: -10;
              --ha-card-border-radius: 10px;
              background: transparent;
              {% set file = state_attr('select.ugreen_nas_lovelace_device_select', 'selected_image_file') | default('', true) %}
              {% if file %}
                background-image: url("/local/community/ugreen/{{ file }}");
              {% else %}
                background-image: url("/local/community/ugreen/default_picture.png");
              {% endif %}
              background-repeat: no-repeat;
              background-position: center;
              background-size: contain;
            }
        elements:
          - type: custom:button-card
            style:
              left: 50%
              top: 6%
            entity: none
            show_label: true
            label: |
              [[[
                const slug =
                  states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                if (!slug) return '';
                const get = (suffix, fallback = '—') =>
                  hass.states[`sensor.${slug}_${suffix}`]?.state ?? fallback;
                const iconStyle = 'width:0.95em;height:0.95em;vertical-align:middle;margin-right:0.5em;margin-bottom:2.5em;color:currentColor;';
                return [
                  `<ha-icon icon="mdi:nas" style="${iconStyle}"></ha-icon>${get('nas_model')}`,
                  `<ha-icon icon="mdi:tag-outline" style="${iconStyle}"></ha-icon>${get('nas_ugos_version')}`,
                ].join('&nbsp;&nbsp;&nbsp;');
              ]]]
            tap_action:
              action: none
            hold_action:
              action: none
            double_tap_action:
              action: none
            styles:
              card:
                - background: transparent
                - border: 0
              grid:
                - grid-template-areas: "\"l\""
              label:
                - color: white
                - font-size: 1.3vh
                - line-height: 3
                - padding: 0
                - margin: 0
          - type: custom:button-card
            style:
              left: 50%
              top: 82%
              width: 90%
              transform: translate(-50%, -50%)
            entity: none
            show_label: true
            label: |
              [[[
                const slug =
                  states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                if (!slug) return '';

                const get = (suffix, fallback = '—') =>
                  hass.states[`sensor.${slug}_${suffix}`]?.state ?? fallback;

                return `${get('system_message')}\n${get('temperature_message')}`;
              ]]]
            tap_action:
              action: none
            hold_action:
              action: none
            double_tap_action:
              action: none
            styles:
              card:
                - background: transparent
                - box-shadow: none
                - border: none
              grid:
                - grid-template-areas: "\"l\""
              label:
                - color: white
                - font-size: 1.3vh
                - line-height: 1
                - white-space: pre-line
                - padding: 0
                - margin: 0
  - type: grid
    column_span: 2
    cards:
      - type: heading
        heading: Details
        heading_style: title
        grid_options:
          columns: 4
          rows: 1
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
        show_state: false
        show_label: true
        label: |
          [[[
            const slug =
              states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
            if (!slug) return '';
            const get = (suffix, fallback = '—') =>
              hass.states[`sensor.${slug}_${suffix}`]?.state ?? fallback;
            const formatRam = (value) => {
              if (value === '—') return value;
              return String(value).match(/[a-zA-Z]/) ? value : `${value} GB`;
            };
            const iconStyle = 'width:0.95em;height:0.95em;vertical-align:middle;margin-right:0.22em;margin-bottom:2.5em;color:currentColor;';
            return [
              `<ha-icon icon="mdi:cpu-64-bit" style="${iconStyle}"></ha-icon>${get('cpu_model')}`,
              `<ha-icon icon="mdi:cpu-64-bit" style="${iconStyle}"></ha-icon>${get('cpu_cores')} Cores`,
              `<ha-icon icon="mdi:cpu-64-bit" style="${iconStyle}"></ha-icon>${get('cpu_threads')} Threads`,
              `<ha-icon icon="mdi:speedometer" style="${iconStyle}"></ha-icon>${get('cpu_speed')} MHz`,
              `<ha-icon icon="mdi:memory" style="${iconStyle}"></ha-icon>${formatRam(get('ram_total_size'))}`,
            ].join('&nbsp;&nbsp;&nbsp;');
          ]]]
        tap_action:
          action: none
        hold_action:
          action: none
        double_tap_action:
          action: none
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: "\"l\""
            - grid-template-columns: 1fr
            - grid-template-rows: min-content
          label:
            - justify-self: end
            - text-align: right
            - white-space: nowrap
            - color: var(--secondary-text-color)
            - font-size: 1.5vh
            - line-height: 3
            - padding: 0
            - margin: 0
        grid_options:
          columns: 14
          rows: 1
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
                - entity: text.ugreen_nas_lovelace_entity_filter
                  name: Filter text
                  icon: mdi:filter-variant
                  card_mod:
                    style:
                      .: |
                        :host {
                          display: block;
                          border: none !important;
                          box-shadow: none !important;
                          --icon-primary-color: white;
                        }
                        "ha-textfield $": |
                          md-outlined-text-field,
                          md-filled-text-field,
                          .mdc-text-field,
                          .mdc-text-field--outlined,
                          .mdc-text-field--filled {
                            border: none !important;
                            box-shadow: none !important;
                            outline: none !important;

                            --ha-input-border-width: 0px !important;
                            --ha-input-border-color: transparent !important;
                            --ha-input-fill-color: rgba(255, 255, 255, 0.06) !important;
                            --md-filled-text-field-container-color: rgba(255, 255, 255, 0.06) !important;
                          }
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
                  input {
                    color: white !important;
                    font-size: 2vh !important;
                  }
          right:
            card:
              type: custom:button-card
              entity: text.ugreen_nas_lovelace_entity_filter
              icon: mdi:close-circle
              tap_action:
                action: call-service
                service: text.set_value
                target:
                  entity_id: text.ugreen_nas_lovelace_entity_filter
                data:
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
      - type: custom:button-card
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
        triggers_update:
          - select.ugreen_nas_lovelace_device_select
        grid_options:
          columns: full
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: "\"disks\""
            - grid-template-columns: 1fr
            - grid-template-rows: 1fr
          custom_fields:
            disks:
              - display: block
        custom_fields:
          disks:
            card:
              type: custom:auto-entities
              show_empty: false
              card_param: cards
              card:
                type: grid
                columns: |
                  [[[
                    const attrs = states['select.ugreen_nas_lovelace_device_select']?.attributes || {};
                    const slug = attrs.selected_slug || '';
                    const requestedCols = Number(attrs.selected_disk_columns || 4);
                    let visibleDiskCount = 0;
                    for (const [entityId, st] of Object.entries(states)) {
                      const kind = st?.attributes?.UGNAS_summary_entity_for;
                      if (
                        entityId.startsWith(`sensor.${slug}`) &&
                        (kind === 'Disk' || kind === 'Cache Disk')
                      ) {
                        visibleDiskCount += 1;
                      }
                    }
                    return Math.max(1, Math.min(requestedCols, visibleDiskCount || requestedCols));
                  ]]]
                square: false
              sort:
                method: attribute
                attribute: Slot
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
                        [[[[ return entity?.attributes?.Slot || ''; ]]]]
                      icon: |
                        [[[[
                          const disktype = entity?.attributes?.Type;
                          if (disktype === 'SSD') return 'mdi:mirror-rectangle';
                          if (disktype === 'M.2') return 'mdi:chip';
                          return 'mdi:harddisk';
                        ]]]]
                      state_display: >
                        [[[[ return (entity?.attributes?.Size || '') + ' • ' +
                        (entity?.attributes?.Temperature || ''); ]]]]
                      styles:
                        card:
                          - display: |
                              [[[[
                                const slug = states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                                return slug && entity?.entity_id?.startsWith(`sensor.${slug}`) ? 'block' : 'none';
                              ]]]]
                          - background-color: transparent
                          - border-radius: 12px
                          - padding: 8px
                          - height: 90px
                        icon:
                          - color: >
                              [[[[ return entity?.state === 'Normal' ? 'rgba(0,
                              128, 0)' : 'var(--error-color, #f44336)'; ]]]]
                        name:
                          - font-weight: 600
                        state:
                          - font-size: 0.7em
                          - opacity: 0.9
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
                        [[[[ return entity?.attributes?.Slot || ''; ]]]]
                      icon: |
                        [[[[
                          const disktype = entity?.attributes?.Type;
                          if (disktype === 'SSD') return 'mdi:mirror-rectangle';
                          if (disktype === 'M.2') return 'mdi:chip';
                          return 'mdi:harddisk';
                        ]]]]
                      state_display: >
                        [[[[ return (entity?.attributes?.Size || '') + ' • ' +
                        (entity?.attributes?.Temperature || ''); ]]]]
                      styles:
                        card:
                          - display: |
                              [[[[
                                const slug = states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                                return slug && entity?.entity_id?.startsWith(`sensor.${slug}`) ? 'block' : 'none';
                              ]]]]
                          - background-color: transparent
                          - border-radius: 12px
                          - padding: 8px
                          - height: 90px
                        icon:
                          - color: >
                              [[[[ return entity?.state === 'Normal' ? 'rgba(0,
                              128, 0)' : 'var(--error-color, #f44336)'; ]]]]
                        name:
                          - font-weight: 600
                        state:
                          - font-size: 0.7em
                          - opacity: 0.9
      - type: custom:button-card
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
        triggers_update:
          - select.ugreen_nas_lovelace_device_select
        grid_options:
          columns: 12
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: "\"pools\""
            - grid-template-columns: 1fr
            - grid-template-rows: 1fr
          custom_fields:
            pools:
              - display: block
        custom_fields:
          pools:
            card:
              type: custom:auto-entities
              show_empty: true
              card_param: cards
              card:
                type: grid
                columns: |
                  [[[
                    const attrs = states['select.ugreen_nas_lovelace_device_select']?.attributes || {};
                    const slug = attrs.selected_slug || '';
                    const requestedCols = Number(attrs.selected_pool_columns || 2);

                    let visiblePoolCount = 0;
                    for (const [entityId, st] of Object.entries(states)) {
                      const kind = st?.attributes?.UGNAS_summary_entity_for;
                      if (
                        entityId.startsWith(`sensor.${slug}`) &&
                        kind === 'Pool'
                      ) {
                        visiblePoolCount += 1;
                      }
                    }

                    return Math.max(1, Math.min(requestedCols, visiblePoolCount || requestedCols));
                  ]]]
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
                        [[[[
                          const a = entity?.attributes?.['Available Size'];
                          return '➠ ' + (a ?? '—');
                        ]]]]
                      icon: |
                        [[[[ return 'mdi:database'; ]]]]
                      state_display: |
                        [[[[
                          const used = entity?.attributes?.['Used Size'] ?? '—';
                          const disks = entity?.attributes?.['Disk Count'] ?? '—';
                          return `${used} on ${disks} Disks`;
                        ]]]]
                      name: |
                        [[[[
                          const n = entity?.attributes?.Name ?? entity?.attributes?.Label ?? entity?.name ?? 'POOL';
                          const lvl = entity?.attributes?.Level ?? entity?.attributes?.Raid ?? '';
                          const name = String(n).toUpperCase();
                          const level = String(lvl || '').toUpperCase();
                          return level ? `${name} • ${level}` : name;
                        ]]]]
                      size: 50px
                      styles:
                        grid:
                          - grid-template-areas: "'i n' 'i s' 'i l'"
                          - grid-template-columns: 50px 1fr
                          - grid-template-rows: auto
                        card:
                          - display: |
                              [[[[
                                const slug = states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                                return slug && entity?.entity_id?.startsWith(`sensor.${slug}`) ? 'block' : 'none';
                              ]]]]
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
                          - color: >
                              [[[[ return entity?.state === 'Normal' ?
                              'rgba(0,128,0)' : 'var(--error-color,#f44336)';
                              ]]]]
      - type: custom:button-card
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
        triggers_update:
          - select.ugreen_nas_lovelace_device_select
        grid_options:
          columns: 12
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: "\"volumes\""
            - grid-template-columns: 1fr
            - grid-template-rows: 1fr
          custom_fields:
            volumes:
              - display: block
        custom_fields:
          volumes:
            card:
              type: custom:auto-entities
              show_empty: true
              card_param: cards
              card:
                type: grid
                columns: |
                  [[[
                    const attrs = states['select.ugreen_nas_lovelace_device_select']?.attributes || {};
                    const slug = attrs.selected_slug || '';
                    const requestedCols = Number(attrs.selected_volume_columns || 2);

                    let visibleVolumeCount = 0;
                    for (const [entityId, st] of Object.entries(states)) {
                      const kind = st?.attributes?.UGNAS_summary_entity_for;
                      if (entityId.startsWith(`sensor.${slug}`) && kind === 'Volume') {
                        visibleVolumeCount += 1;
                      }
                    }

                    return Math.max(1, Math.min(requestedCols, visibleVolumeCount || requestedCols));
                  ]]]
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
                        [[[[
                          return (entity?.attributes?.Label || '—') + ' • ' + (entity?.attributes?.Filesystem || '—');
                        ]]]]
                      label: |
                        [[[[
                          return '➠ ' + (entity?.attributes?.['Available Size'] ?? '—');
                        ]]]]
                      state_display: |
                        [[[[
                          const attribs = entity?.attributes || {};
                          const pool = attribs.UGNAS_pool_index;
                          const vol = attribs.UGNAS_volume_index;
                          const slug = states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                          const base = `sensor.${slug}_pool_${pool}_volume_${vol}`;
                          const used = Number(hass.states[`${base}_used_size_raw`]?.state);
                          const total = Number(hass.states[`${base}_total_size_raw`]?.state);

                          if (!Number.isFinite(used) || !Number.isFinite(total) || total <= 0) {
                            return `<small>${attribs['Used Size'] ?? '—'} of ${attribs['Total Size'] ?? '—'}</small>`;
                          }

                          const percent = Math.round((used * 100) / total);
                          return `<small>${attribs['Used Size'] ?? '—'} of ${attribs['Total Size'] ?? '—'} (${percent}%)</small>`;
                        ]]]]
                      styles:
                        card:
                          - display: |
                              [[[[
                                const slug = states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                                return slug && entity?.entity_id?.startsWith(`sensor.${slug}`) ? 'block' : 'none';
                              ]]]]
                          - height: 90px
                          - border-radius: 12px
                          - background-color: transparent
                          - background-clip: padding-box
                          - background-image: |
                              [[[[
                                const attribs = entity?.attributes || {};
                                const pool = attribs.UGNAS_pool_index;
                                const vol = attribs.UGNAS_volume_index;
                                const slug = states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                                const base = `sensor.${slug}_pool_${pool}_volume_${vol}`;
                                const used = Number(hass.states[`${base}_used_size_raw`]?.state);
                                const total = Number(hass.states[`${base}_total_size_raw`]?.state);

                                if (!Number.isFinite(used) || !Number.isFinite(total) || total <= 0) {
                                  return 'transparent';
                                }

                                const percent = Math.round((used * 100) / total);

                                let rgb = '0,128,0';
                                if (percent >= 90) rgb = '178,34,34';
                                else if (percent >= 75) rgb = '255,165,0';
                                else if (percent >= 66) rgb = '204,204,0';

                                return `linear-gradient(to right,
                                  rgba(${rgb},1) 0%,
                                  rgba(${rgb},1) ${percent}%,
                                  rgba(${rgb},0) ${percent}%,
                                  rgba(${rgb},0) 100%)`;
                              ]]]]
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
              border: 0;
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
                    const search =
                      (states['text.ugreen_nas_lovelace_entity_filter']?.state || '').toLowerCase();

                    const selectedSlug =
                      states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';

                    if (!selectedSlug) return [];

                    return Object.values(states)
                      .filter(e => e.entity_id.startsWith(`sensor.${selectedSlug}`))
                      .filter(e => search === '' || (e.attributes.friendly_name || '').toLowerCase().includes(search))
                      .filter(e => !e.entity_id.endsWith('_raw'))
                      .sort((a, b) => {
                        const catA = (a.attributes.UGNAS_part_category || '').toLowerCase();
                        const catB = (b.attributes.UGNAS_part_category || '').toLowerCase();

                        if (catA < catB) return -1;
                        if (catA > catB) return 1;

                        const nameA = (a.attributes.friendly_name || '').toLowerCase();
                        const nameB = (b.attributes.friendly_name || '').toLowerCase();

                        return nameA.localeCompare(nameB, undefined, { numeric: true, sensitivity: 'base' });
                      })
                      .map(e => ({
                        entity: e.entity_id,
                        type: 'custom:button-card',
                        template: 'ugreen_nas_template'
                      }));
                  ]]]
              grid_options:
                columns: 24
                rows: auto
```
</details>

- ✅ save and close the page creation window
- ✅ Done - enjoy your new page!

_Example screens of page creation (unfortunately available in German language only)_

<img width="30%" alt="image6" src="https://github.com/user-attachments/assets/9f90f730-4353-43f4-a0bb-981492fd626f" />&nbsp;&nbsp;&nbsp;&nbsp;<img width="30%" alt="image7" src="https://github.com/user-attachments/assets/863b70c2-34ae-4fb1-9dfc-7c2f04a33adc" /><br/><br/>


## 🚀 Optional step 3: Fine-tuning the dashboard

Most likely, the dashboard will not fit to your individual NAS configuration. But as the dashboard is built from several separate cards, it is easy to modify it. Also, for each NAS you can have individual settings like picture, number of disks / pools / volumes in one row etc. To change these, go to `Settings > Devices and Services > UGreen`, click the gear icon on the right hand side of your NAS, and change the individual settings.

Here a list of the default pictures that are shipped with the integration, including their file names that you can put into the 'picture' text field when editing the NAS settings (watch out: no capital letters!). If you want to add your own pictures: Put it into the `www/community/ugreen` folder, that's where the dashboard is looking for the picture files.

<img alt="image10" src="https://github.com/user-attachments/assets/d7978431-a74f-4959-bb7c-208d6c79b966" />
<br/><br/><br/>

## 📌 Roadmap / Future improvements

- **💯 Feature:** Page is not yet fully responsive on mobile phones (Status: Planned for implementation. The top areas are fine, but the big card area needs some adjustment of formatting based on detected viewport (2 columns on mobile devices, 5 on PC HD screens)).<br/>
<img width="30%" alt="image8" src="https://github.com/user-attachments/assets/f9f964e2-0d8f-4190-8cc8-6d1bf7eecdd2" />&nbsp;&nbsp;&nbsp;&nbsp;<img width="30%" alt="image7" src="https://github.com/user-attachments/assets/56856170-ef04-41f2-ba7e-ce4d74df854f" /><br/><br/>
- **✅ Feature:** Disks statuses and temperatures not yet implemented as separate card (Status: Planned for implementation. There will be an auto-entity element, replacing the top right text with a list disc-by-disc with colorized status icon + text + current temperature).<br/><br/>
- **✅ Feature:** Picture to be replaced with picture-elements card (Status: Planned for implementation. This will allow for moving the current status texts top-right onto the picture, making room for above disks status card).<br/><br/>
- **💯 Design:** Card colors still to be 'optimized' - I picked the first colors that came into my mind when grouping the cards by new attribute `nas_part_category`.<br/><br/>
- **💯 Design/Feature:** From it's beginning I was closely monitoring the development of [Benjamin's Gauge Card Pro](https://github.com/benjamin-dcs/gauge-card-pro) for some of my other projects. This card will provides a real gradient in gauges, plus the possibility to display additional information. It's tempting me to utilize it within this project; however, this would one more dependency to be installed.<br/><br/>
- **💯 Design:** In the end, all current elements would need a final polishing, and probably also code optimization. Help is always appreciated - any takers / volunteers? ;)
