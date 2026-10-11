<br/>
This is a Lovelace example page to show you how to use the entities of the integration on your dashboard:
<br/><br/>
<a href="images/05/example_dashboard.png">
  <img alt="Example dashboard" src="images/05/example_dashboard.png" />
</a>
<br/><br/><br/>

> [!NOTE]
> _**In case of future integration updates:**_ Please make sure you follow this procedure again and replace the existing code, as new / improved features usually also require a dashboard update. HACS is not capable of accessing / updating dashboard views, so unfortunately, there is no known way to bring forward any dashboard changes and improvements to you automatically. You will have to keep the code updated manually.<br/><br/>We are striving to make this as easy as possible for you - just go through all copy / paste steps again and simply replace the existing code with the new one on this page (takes 5-10 minutes). Just replace the `button_card_templates:` in the dashboard YAML, and the `entire page` code in the view's ('page') YAML.<br/><br/>Also note that this will of course revert any alterations you made to the default code below - so it is recommended to have list and a backup / copy of your alterations on hand before proceeding to the code replacement.

<br/>

## 👉 Preparations

Please make sure you have the following dashboard add-on's ready before proceeding. All of them are well-known, wide-spread and available through HACS - no 'experimental latest fancy staff' amongst it:

- ✅ the famous [button-card](https://github.com/custom-cards/button-card) by Rom Rider (which I am using in all my projects),
- ✅ the wonderful [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) card by Thomas Loven,
- ✅ the mighty [card-mod](https://github.com/thomasloven/lovelace-card-mod) by Thomas Loven (also a default in all my projects),
- ✅ and the easy-to-use [mini-graph](https://github.com/kalkih/mini-graph-card) card by Karl Kihlström.

<br/>

## 🛠️ Step 1: The button-card template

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
    state_display: |
      [[[
        return hass.formatEntityState(entity)
          .replace(/([.,]\d*?[1-9])0+(?=\D|$)|([.,])0+(?=\D|$)/g,
            (_, decimals, separator) => decimals || '');
      ]]]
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
                case 'Backup':
                  return '#8c8c73';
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
        - margin-top: -1.75vh
        - width: 100%
        - padding: 0 4px
        - height: 7vh
        - overflow: hidden
        - text-overflow: ellipsis
        - -webkit-line-clamp: 2
        - -webkit-box-orient: vertical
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

<br/>

## 🛠️ Step 2: The dashboard page

_**Description of this step:**_ We are adding a new page ('view'), then replacing it's entire YAML with our own code.<br/>
_**Important to know**_: Yes - in this step we _WANT_ to replace every single line of code that is already there (the opposite of the step above).<br/>

**Step-by-step:**
- ✅ navigate to the dashboard where you copy/pasted the template before
- ✅ click the pencil top-right for edit mode
- ✅ click '+' to add a view - DONT EDIT ANYTHING!
- ✅ click the three-dots menu in the window and choose `Edit in YAML`
- ✅ delete the automatically created line - don't leave any spaces!
- ✅ click below ↓ to show/hide the page code
- ✅ copy the code (hint: use the `copy` button below)

<details>
<summary>Click to show / hide the page code - use the button to the right to copy it</summary>

```yaml
title: UGreen NAS
path: ugreen-nas-2026-11-1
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
        grid_options:
          columns: 6
          rows: 1
        card_mod:
          style: |
            ha-card {
              background: transparent;
              --ha-heading-card-title-font-size: 4vh;
              --ha-heading-card-subtitle-font-size: 4vh;
              --ha-heading-card-title-color: white;
              --ha-heading-card-subtitle-color: white;
            }
      - type: custom:button-card
        entity: none
        tap_action:
          action: none
        hold_action:
          action: none
        double_tap_action:
          action: none
        triggers_update:
          - select.ugreen_nas_lovelace_device_select
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
            - border-radius: 0
          grid:
            - grid-template-areas: '"nas_select"'
            - grid-template-columns: 1fr
            - grid-template-rows: 5.5vh
            - align-items: center
        custom_fields:
          nas_select:
            card:
              type: entities
              entities:
                - entity: select.ugreen_nas_lovelace_device_select
                  name: Select the NAS to show
                  icon: mdi:nas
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
                    background: transparent;
                    border: none;
                    box-shadow: none;
                  }
                  #states {
                    padding: 0 !important;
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
            - grid-template-areas: '"plots"'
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
                  line_color: '#00ff26'
                  line_width: 7
                  color_thresholds:
                    - value: 20
                      color: '#00ff26'
                    - value: 50
                      color: '#ddff00'
                    - value: 60
                      color: '#ff8c00'
                    - value: 80
                      color: '#ff5900'
                    - value: 90
                      color: '#ff0000'
                  show:
                    extrema: true
                    name_adaptive_color: true
                    icon_adaptive_color: true
                  card_mod:
                    style: |
                      ha-card {
                        background: transparent;
                        color: white;
                        border-color: #404040;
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
                  line_color: '#00ff26'
                  line_width: 7
                  color_thresholds:
                    - value: 20
                      color: '#00ff26'
                    - value: 50
                      color: '#ddff00'
                    - value: 60
                      color: '#ff8c00'
                    - value: 80
                      color: '#ff5900'
                    - value: 90
                      color: '#ff0000'
                  show:
                    extrema: true
                    name_adaptive_color: true
                    icon_adaptive_color: true
                  card_mod:
                    style: |
                      ha-card {
                        background: transparent;
                        color: white;
                        border-color: #404040;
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
                  line_color: '#00ff26'
                  line_width: 7
                  color_thresholds:
                    - value: 20
                      color: '#00ff26'
                    - value: 50
                      color: '#ddff00'
                    - value: 60
                      color: '#ff8c00'
                    - value: 80
                      color: '#ff5900'
                    - value: 90
                      color: '#ff0000'
                  show:
                    extrema: true
                    name_adaptive_color: true
                    icon_adaptive_color: true
                  card_mod:
                    style: |
                      ha-card {
                        background: transparent;
                        color: white;
                        border-color: #404040;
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
              action: javascript
              javascript: |
                [[[
                  const slug = hass.states['select.ugreen_nas_lovelace_device_select']
                    ?.attributes?.selected_slug;
                  const update = hass.states[`sensor.${slug}_nas_ugos_update_available`];
                  if (!slug || update?.state !== 'True') return;

                  const a = update.attributes;
                  const text = [
                    `Aktuelle Version: ${a.installed_version || '—'}`,
                    `Neue Version: ${a.available_version || '—'}`,
                    `Release-Datum: ${a.release_date || '—'}`,
                    `Updatetext:\n${a.release_notes || '—'}`,
                  ].join('\n\n');

                  const dialog = document.createElement('dialog');
                  const theme = getComputedStyle(this);
                  Object.assign(dialog.style, {
                    width: 'min(90vw, 750px)',
                    maxHeight: '85vh',
                    boxSizing: 'border-box',
                    padding: '20px',
                    border: 'none',
                    borderRadius: '12px',
                    background: theme.getPropertyValue('--card-background-color') || '#fff',
                    color: theme.getPropertyValue('--primary-text-color') || '#222',
                    boxShadow: '0 8px 30px #0006',
                  });

                  const title = document.createElement('h3');
                  title.textContent = 'UGOS Update';
                  title.style.margin = '0 0 16px';

                  const content = document.createElement('div');
                  content.textContent = text;
                  Object.assign(content.style, {
                    maxHeight: 'calc(85vh - 130px)',
                    overflowY: 'auto',
                    overflowWrap: 'anywhere',
                    whiteSpace: 'pre-wrap',
                    lineHeight: '1.5',
                  });

                  const footer = document.createElement('div');
                  footer.style.cssText = 'text-align:right;margin-top:20px';

                  const close = document.createElement('button');
                  close.textContent = 'Schließen';
                  close.style.cssText = 'padding:8px 18px;cursor:pointer';
                  close.onclick = () => dialog.close();

                  footer.append(close);
                  dialog.append(title, content, footer);
                  dialog.addEventListener('close', () => dialog.remove(), {once: true});
                  document.body.append(dialog);
                  dialog.showModal();
                ]]]
            hold_action:
              action: none
            double_tap_action:
              action: none
            styles:
              card:
                - background: transparent
                - border: 0
              grid:
                - grid-template-areas: '"l"'
              label:
                - color: |
                    [[[
                      const slug = states['select.ugreen_nas_lovelace_device_select']
                        ?.attributes?.selected_slug;
                      return states[`sensor.${slug}_nas_ugos_update_available`]?.state === 'True'
                        ? 'red' : 'white';
                    ]]]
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
                - grid-template-areas: '"l"'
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
          columns: 6
          rows: 1
        card_mod:
          style: |
            ha-card {
              background: transparent;
              --ha-heading-card-title-font-size: 4vh;
              --ha-heading-card-subtitle-font-size: 4vh;
              --ha-heading-card-title-color: white;
              --ha-heading-card-subtitle-color: white;
            }
      - type: custom:button-card
        entity: none
        tap_action:
          action: none
        hold_action:
          action: none
        double_tap_action:
          action: none
        triggers_update:
          - select.ugreen_nas_lovelace_device_select
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
            - border-radius: 0
          grid:
            - grid-template-areas: '"fan_mode"'
            - grid-template-columns: 1fr
            - grid-template-rows: 5.5vh
            - align-items: center
            - margin-right: 20px
        custom_fields:
          fan_mode:
            card:
              type: entities
              entities:
                - name: Fan Mode
                  entity: |
                    [[[
                      const slug =
                        states['select.ugreen_nas_lovelace_device_select']
                          ?.attributes?.selected_slug || 'ugreen_nas';

                      const exact = `select.${slug}_fan_mode`;

                      return states[exact]
                        ? exact
                        : Object.keys(states).find(
                            entityId =>
                              entityId.startsWith('select.') &&
                              entityId.endsWith(`_${slug}_fan_mode`)
                          ) || exact;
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
                    background: transparent;
                    border: none;
                    box-shadow: none;
                  }
                  #states {
                    padding: 0 !important;
                  }
        grid_options:
          rows: 1
          columns: 5
      - type: custom:button-card
        entity: none
        tap_action:
          action: none
        hold_action:
          action: none
        double_tap_action:
          action: none
        triggers_update:
          - select.ugreen_nas_lovelace_device_select
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
            - border-radius: 0
          grid:
            - grid-template-areas: '"power_mode"'
            - grid-template-columns: 1fr
            - grid-template-rows: 5.5vh
            - align-items: center
            - align-items: center
            - margin-right: 20px
        custom_fields:
          power_mode:
            card:
              type: entities
              entities:
                - name: Power Mode
                  entity: |
                    [[[
                      const slug =
                        states['select.ugreen_nas_lovelace_device_select']
                          ?.attributes?.selected_slug || 'ugreen_nas';

                      const exact = `select.${slug}_power_mode`;

                      return states[exact]
                        ? exact
                        : Object.keys(states).find(
                            entityId =>
                              entityId.startsWith('select.') &&
                              entityId.endsWith(`_${slug}_power_mode`)
                          ) || exact;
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
                    background: transparent;
                    border: none;
                    box-shadow: none;
                  }
                  #states {
                    padding: 0 !important;
                  }
        grid_options:
          rows: 1
          columns: 5
      - type: custom:button-card
        entity: none
        grid_options:
          rows: 1
          columns: 8
        show_icon: false
        show_name: false
        show_state: false
        styles:
          card:
            - height: 5.5vh
            - background: transparent
            - border: none
            - box-shadow: none
            - padding: 0
            - margin: 0
          grid:
            - grid-template-areas: '"wakeup shutdown restart"'
            - grid-template-columns: 1fr 1fr 1fr
            - grid-template-rows: 5.5vh
            - column-gap: 0.3vw
            - align-items: center
        custom_fields:
          wakeup:
            card:
              type: custom:button-card
              name: Wake Up
              icon: mdi:power
              show_icon: true
              show_name: true
              styles:
                card:
                  - min-height: 2em
                  - height: 2.75em !important;
                  - padding: 0 0.6vw
                  - overflow: hidden
                  - border-radius: 12px
                  - background-color: transparent
                  - border-color: '#808080'
                  - border-style: solid
                  - border-width: 2px
                  - color: white
                grid:
                  - grid-template-areas: '"i n"'
                  - grid-template-columns: 1vh 1fr
                  - column-gap: 0.3vw
                  - align-items: start
                icon:
                  - width: 1.62vh
                  - color: green
                name:
                  - font-size: 1.25vh
                  - font-weight: 300
                  - justify-self: center
              tap_action:
                action: call-service
                service: button.press
                confirmation:
                  text: Wake up the NAS?
                target:
                  entity_id: |
                    [[[
                      const slug =
                        states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || 'ugreen_nas';
                      return `button.${slug}_power_action_wake_up`;
                    ]]]
          shutdown:
            card:
              type: custom:button-card
              name: Shutdown
              icon: mdi:power
              show_icon: true
              show_name: true
              styles:
                card:
                  - min-height: 2em
                  - height: 2.75em !important;
                  - padding: 0 0.6vw
                  - overflow: hidden
                  - border-radius: 12px
                  - background-color: transparent
                  - border-color: '#808080'
                  - border-style: solid
                  - border-width: 2px
                  - color: white
                grid:
                  - grid-template-areas: '"i n"'
                  - grid-template-columns: 1vh 1fr
                  - column-gap: 0.3vw
                  - align-items: center
                icon:
                  - width: 1.62vh
                  - color: var(--error-color)
                name:
                  - font-size: 1.25vh
                  - font-weight: 300
                  - justify-self: center
              tap_action:
                action: call-service
                service: button.press
                confirmation:
                  text: Shutdown the NAS?
                target:
                  entity_id: |
                    [[[
                      const slug =
                        states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || 'ugreen_nas';
                      return `button.${slug}_power_action_shutdown`;
                    ]]]
          restart:
            card:
              type: custom:button-card
              name: Restart
              icon: mdi:restart
              show_icon: true
              show_name: true
              styles:
                card:
                  - min-height: 2em
                  - height: 2.75em !important;
                  - padding: 0 0.6vw
                  - overflow: hidden
                  - border-radius: 12px
                  - background-color: transparent
                  - border-color: '#808080'
                  - border-style: solid
                  - border-width: 2px
                  - color: white
                grid:
                  - grid-template-areas: '"i n"'
                  - grid-template-columns: 1vh 1fr
                  - column-gap: 0.3vw
                  - align-items: center
                icon:
                  - width: 1.62vh
                  - color: var(--warning-color)
                name:
                  - font-size: 1.25vh
                  - font-weight: 300
                  - justify-self: center
              tap_action:
                action: call-service
                service: button.press
                confirmation:
                  text: Restart the NAS?
                target:
                  entity_id: |
                    [[[
                      const slug =
                        states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || 'ugreen_nas';
                      return `button.${slug}_power_action_reboot`;
                    ]]]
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
            - grid-template-areas: '"disks"'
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
                        entityId.startsWith(`sensor.${slug}_`) &&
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
                  - entity_id: |
                      [[[
                        const slug =
                          states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                        return slug ? `sensor.${slug}_*` : 'sensor.none_*';
                      ]]]
                    attributes:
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
                          - background-color: transparent
                          - border-color: '#404040'
                          - border-radius: 12px
                          - padding: 8px
                          - height: 90px
                        icon:
                          - color: >
                              [[[[ return entity?.state === 'Normal' ? 'rgba(0,
                              128, 0)' : 'var(--error-color, #f44336)'; ]]]]
                        name:
                          - font-weight: 600
                          - color: white
                        state:
                          - font-size: 0.7em
                          - opacity: 0.9
                          - color: white
                  - entity_id: |
                      [[[
                        const slug =
                          states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                        return slug ? `sensor.${slug}_*` : 'sensor.none_*';
                      ]]]
                    attributes:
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
            - grid-template-areas: '"pools"'
            - grid-template-columns: 1fr
            - grid-template-rows: 1fr
          custom_fields:
            pools:
              - display: block
        custom_fields:
          pools:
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
                  - entity_id: |
                      [[[
                        const slug =
                          states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                        return slug ? `sensor.${slug}_*` : 'sensor.none_*';
                      ]]]
                    attributes:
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
                          const free =
                            entity?.attributes?.Free ??
                            entity?.attributes?.['Available Size'];

                          const formatted = String(free ?? '—')
                            .replace(/\.00(?=\s|$)/, '');

                          return '➠ ' + formatted;
                        ]]]]
                      icon: |
                        [[[[ return 'mdi:database'; ]]]]
                      state_display: |
                        [[[[
                          const used =
                            entity?.attributes?.Used ??
                            entity?.attributes?.['Used Size'] ??
                            '—';

                          const disks =
                            entity?.attributes?.['Disk Count'] ??
                            entity?.attributes?.['Member Disks']?.length ??
                            '—';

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
                          - grid-template-areas: '''i n'' ''i s'' ''i l'''
                          - grid-template-columns: 50px 1fr
                          - grid-template-rows: auto
                        card:
                          - height: 90px
                          - overflow: hidden
                          - border-radius: 12px
                          - background-color: transparent
                          - border-color: '#404040'
                          - color: white;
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
                          - margin-top: -6px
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
            - grid-template-areas: '"volumes"'
            - grid-template-columns: 1fr
            - grid-template-rows: 1fr
          custom_fields:
            volumes:
              - display: block
        custom_fields:
          volumes:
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
                  - entity_id: |
                      [[[
                        const slug =
                          states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
                        return slug ? `sensor.${slug}_*` : 'sensor.none_*';
                      ]]]
                    attributes:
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
                          const attribs = entity?.attributes || {};
                          const free = attribs.Free ?? attribs['Available Size'];
                          const formatted = String(free ?? '—').replace(/\.00(?=\s|$)/, '');
                          return `➠ ${formatted}`;
                        ]]]]
                      state_display: |
                        [[[[
                          const attribs = entity?.attributes || {};
                          const formatSize = value =>
                            String(value ?? '—').replace(/\.00(?=\s|$)/, '');

                          const usedDisplay = formatSize(
                            attribs.Used ?? attribs['Used Size']
                          );
                          const sizeDisplay = formatSize(
                            attribs.Size ?? attribs['Total Size']
                          );

                          const pool = attribs.UGNAS_pool_index;
                          const vol = attribs.UGNAS_volume_index;
                          const slug =
                            states['select.ugreen_nas_lovelace_device_select']
                              ?.attributes?.selected_slug || '';
                          const base = `sensor.${slug}_pool_${pool}_volume_${vol}`;

                          const summaryUsed = Number.parseFloat(attribs['Used (raw)']);
                          const summarySize = Number.parseFloat(attribs['Size (raw)']);

                          const used = Number.isFinite(summaryUsed)
                            ? summaryUsed
                            : Number(hass.states[`${base}_used_size_raw`]?.state);

                          const size = Number.isFinite(summarySize)
                            ? summarySize
                            : Number(hass.states[`${base}_total_size_raw`]?.state);

                          if (!Number.isFinite(used) || !Number.isFinite(size) || size <= 0) {
                            return `<small>${usedDisplay} of ${sizeDisplay}</small>`;
                          }

                          const percent = Math.round((used * 100) / size);
                          return `<small>${usedDisplay} of ${sizeDisplay} (${percent}%)</small>`;
                        ]]]]
                      styles:
                        card:
                          - height: 90px
                          - border-radius: 12px
                          - background-color: transparent
                          - background-clip: padding-box
                          - border-color: '#404040'
                          - color: white;
                          - background-image: |
                              [[[[
                                const attribs = entity?.attributes || {};
                                const pool = attribs.UGNAS_pool_index;
                                const vol = attribs.UGNAS_volume_index;
                                const slug =
                                  states['select.ugreen_nas_lovelace_device_select']
                                    ?.attributes?.selected_slug || '';
                                const base = `sensor.${slug}_pool_${pool}_volume_${vol}`;

                                const summaryUsed = Number.parseFloat(attribs['Used (raw)']);
                                const summarySize = Number.parseFloat(attribs['Size (raw)']);

                                const used = Number.isFinite(summaryUsed)
                                  ? summaryUsed
                                  : Number(hass.states[`${base}_used_size_raw`]?.state);

                                const size = Number.isFinite(summarySize)
                                  ? summarySize
                                  : Number(hass.states[`${base}_total_size_raw`]?.state);

                                if (!Number.isFinite(used) || !Number.isFinite(size) || size <= 0) {
                                  return 'transparent';
                                }

                                const percent = Math.round((used * 100) / size);

                                let rgb = '0,128,0';
                                if (percent >= 90) rgb = '178,34,34';
                                else if (percent >= 75) rgb = '255,115,0';
                                else if (percent >= 66) rgb = '227,176,0';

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
        show_icon: false
        show_name: false
        show_state: false
        show_label: true
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
          label:
            - justify-self: left
            - white-space: nowrap
            - color: lightgrey
            - font-size: 1.6vh
            - line-height: 3
            - padding: 0
            - margin: 0
        label: |
          [[[
            const slug =
              states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';
            if (!slug) return '';

            const get = (suffix, fallback = '—') =>
              hass.states[`sensor.${slug}_${suffix}`]?.state ?? fallback;

            const ramNumber = (value) => {
              if (value === '—') return value;
              return String(value).replace(/\s*GB/i, '').trim();
            };
            
            const formatRamUsage = () => {
              const used = Math.round(ramNumber(get('ram_usage_used_gb')));
              const total = ramNumber(get('ram_total_size'));
              if (used === '—' && total === '—') return '—';
              if (used === '—') return `${total} GB`;
              if (total === '—') return `${used} GB`;
              return `${used} / ${total} GB RAM`;
            };

            const iconStyle = 'width:0.95em;height:0.95em;vertical-align:middle;margin-right:0.22em;margin-bottom:2.5em;color:currentColor;';
            return [
              `<ha-icon icon="mdi:cpu-64-bit" style="${iconStyle}"></ha-icon>${get('cpu_model')}`,
              `<ha-icon icon="mdi:cpu-64-bit" style="${iconStyle}"></ha-icon>${get('cpu_cores')} Cores`,
              `<ha-icon icon="mdi:cpu-64-bit" style="${iconStyle}"></ha-icon>${get('cpu_threads')} Threads`,
              `<ha-icon icon="mdi:speedometer" style="${iconStyle}"></ha-icon>${get('cpu_speed')} MHz`,
              `<ha-icon icon="mdi:memory" style="${iconStyle}"></ha-icon>${formatRamUsage()}`,
            ].join('&nbsp;&nbsp;&nbsp;');
          ]]]
        tap_action:
          action: none
        hold_action:
          action: none
        double_tap_action:
          action: none
        grid_options:
          columns: 18
          rows: 1
      - type: custom:button-card
        entity: none
        show_icon: false
        show_name: false
        show_state: false
        triggers_update:
          - text.ugreen_nas_lovelace_entity_filter
        styles:
          card:
            - background: transparent
            - box-shadow: none
            - border: none
            - padding: 0
            - margin: 0
            - border-radius: 0
          grid:
            - grid-template-areas: '"left right"'
            - grid-template-columns: 1fr
            - grid-template-rows: 4.6vh
            - column-gap: 0.4vw
            - align-items: center
        custom_fields:
          left:
            card:
              type: entities
              entities:
                - entity: text.ugreen_nas_lovelace_entity_filter
                  icon: mdi:filter-variant
                  name: |
                    [[[
                      const search =
                        (states['text.ugreen_nas_lovelace_entity_filter']?.state || '').toLowerCase();

                      const selectedSlug =
                        states['select.ugreen_nas_lovelace_device_select']?.attributes?.selected_slug || '';

                      if (!selectedSlug) return 'Filter 0 entities (0)';

                      let total = 0;
                      let visible = 0;

                      for (const entity of Object.values(states)) {
                        if (
                          !entity.entity_id.startsWith(`sensor.${selectedSlug}`) ||
                          entity.entity_id.endsWith('_raw')
                        ) {
                          continue;
                        }

                        total += 1;

                        if (
                          search === '' ||
                          (entity.attributes.friendly_name || '').toLowerCase().includes(search)
                        ) {
                          visible += 1;
                        }
                      }

                      return `Filter text (${visible}/${total} entities)`;
                    ]]]
                  card_mod:
                    style:
                      .: |
                        :host {
                          border: none !important;
                          box-shadow: none !important;
                        }

                        :host {
                          --ha-color-form-background: transparent !important;
                          --ha-color-form-background-hover: transparent !important;
                          --ha-color-form-background-focus: transparent !important;
                        }
                      hui-generic-entity-row $: |
                        state-badge {
                          display: none !important;
                        }
                      ha-textfield $: |
                        ha-input {
                          background: transparent !important;
                          --ha-color-form-background: transparent !important;
                          --ha-color-form-background-hover: transparent !important;
                          --ha-color-form-background-focus: transparent !important;
                        }
                      ha-input $: |
                        wa-input::part(base) {
                          background: transparent !important;
                          box-shadow: none !important;
                          border: none !important;
                        }

                        wa-input::part(input) {
                          text-align: left !important;
                          white-space: nowrap !important;
                          overflow: hidden !important;
                          text-overflow: ellipsis !important;
                        }

                        wa-input::part(input)::placeholder {
                          color: transparent !important;
                          opacity: 0 !important;
                        }
              card_mod:
                style: |
                  ha-card {
                    background: transparent;
                    border: none;
                    box-shadow: none;
                    border-radius: 0;
                    overflow: hidden;
                  }
                  #states {
                    padding: 0 !important;
                  }
          right:
            card:
              type: custom:button-card
              entity: text.ugreen_nas_lovelace_entity_filter
              icon: mdi:close-circle
              show_state: false
              show_name: false
              tap_action:
                action: call-service
                service: text.set_value
                target:
                  entity_id: text.ugreen_nas_lovelace_entity_filter
                data:
                  value: ''
              styles:
                card:
                  - background: transparent
                  - box-shadow: none
                  - border: none
                  - padding: 0
                  - margin: 0
                  - width: 3vh
                  - border-radius: 50%
                icon:
                  - color: '#808080'
                  - width: 100%
                  - height: 100%
        grid_options:
          rows: 1
          columns: 6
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
              - max-height: 48vh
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

- ✅ paste the code into HA's YAML field
- ✅ save all windows
- ✅ Done - enjoy your new page!

_Example screens of the page ('view') creation:_

<a href="images/05/editing_page_yaml.png">
  <img width="30%" alt="Editing page YAML" src="images/05/editing_page_yaml.png" />
</a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="images/05/pasting_the_page_code.png">
  <img width="30%" alt="Pasting the page code" src="images/05/pasting_the_page_code.png" />
</a>
<br/><br/>

## 🛠️ Optional step 3: Fine-tuning the dashboard

As more and more information has been added to this section, this has been moved to it's [own page](./06-Fine‐tune-the--premade-dashboard-(or-make-your-own-one)).
<br/><br/>

## 📌 Roadmap / Future improvements

- **💯 Feature:** Page is not yet fully responsive on mobile phones (Status: Planned for implementation. The top areas are fine, but the big card area needs some adjustment of formatting based on detected viewport (2 columns on mobile devices, 5 on PC HD screens)).<br/>
<img width="30%" alt="image8" src="https://github.com/user-attachments/assets/f9f964e2-0d8f-4190-8cc8-6d1bf7eecdd2" />&nbsp;&nbsp;&nbsp;&nbsp;<img width="30%" alt="image7" src="https://github.com/user-attachments/assets/56856170-ef04-41f2-ba7e-ce4d74df854f" /><br/><br/>
- **✅ Feature:** Disks statuses and temperatures not yet implemented as separate card (Status: Planned for implementation. There will be an auto-entity element, replacing the top right text with a list disc-by-disc with colorized status icon + text + current temperature).<br/><br/>
- **✅ Feature:** Picture to be replaced with picture-elements card (Status: Planned for implementation. This will allow for moving the current status texts top-right onto the picture, making room for above disks status card).<br/><br/>
- **✅ Design:** Card colors still to be 'optimized' - I picked the first colors that came into my mind when grouping the cards by new attribute `nas_part_category`.<br/><br/>
- ~~**💯 Design/Feature:** From it's beginning I was closely monitoring the development of [Benjamin's Gauge Card Pro](https://github.com/benjamin-dcs/gauge-card-pro) for some of my other projects. This card will provides a real gradient in gauges, plus the possibility to display additional information. It's tempting me to utilize it within this project; however, this would one more dependency to be installed.~~<br/><br/>
- **💯 Design:** In the end, all current elements would need a final polishing, and probably also code optimization. Help is always appreciated - any takers / volunteers? ;)
