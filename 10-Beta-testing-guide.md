## 👉 Installation of beta versions & how to revert back to release

> [!NOTE]
> HACS will always replace the entire integration folder during updates, so there will be no code leftovers from the previous version. All exisiting devices, entities, recorded data etc will remain, unless explicitely addressed by the code of the new version installed.

**If you want to try out the latest beta, please proceed as follows:**

- Go to HACS,
- filter for `ugreen` and click the integration,
- click the three-dot menu on the right, choose `Update information`,
- click the three-dot menu again and choose `Redownload`,
- a window will appear that lets you choose from all releases on Github,
- pick the topmost item marked `Pre-release`,
- choose `Download` and restart Home Assistant when asked to do so. Done.

You can revert back to the latest official release version the same way. Just pick the topmost **NON** pre-release item on the list.

> [!IMPORTANT]
> After installing the beta, HA will probably show you an update note on the integration. If you want to continue with the beta, don't install the offered 'update', as it will automatically revert back to the latest release version:<br/><p align="center"><img width=90% alt="image1" src="images/10/update_note.png" /></p>

<br/>

## List of changes: v2026.11.1-beta1

> [!NOTE]
> This version comes with some changes to the templates of the example dashboard.

## Changed
- mapped full pool status code set (0-14) and fixed mislabeled codes - see #286, thanks for the Pull Request @jvilhuber,
- assigned battery device class to 'UPS Power Remaining' - see #289, thanks for the  Feature Request @Grabuck,
- globally changed temperature entities from float to int,
- reworked displaying of digits on the example dashboard (e.g. 1.80 TB ➝ 1.8 TB, 64.00 GB ➝ 64 GB etc).


## List of changes: v2026.10.1-beta1

### Fixed
- Fixed a bug where sensors wouldn't be created if HA Core version is <2026.8.x (#280).
- Hiding one-time 404's on startup when the UGOS Backup App is not installed (addendum to #256).


## List of changes: v2026.09.1-beta2

### Bug fixes
- removed S.M.A.R.T. entities introduced in v2026.08, as they are preventing disk sleep (please delete obsolete SMART entities that become unavailable after this)
- improve API error logging even when the returned error is empty

## List of changes: v2026.09.1-beta1

### Added
- optional two-factor authentication support using authenticator app codes.
- trusted-device registration for UGOS accounts with 2FA enabled.
- a separate Advanced settings step to the integration options flow.
- new languages for setup & options flow: ja (jp), ko, zh-Hans (cn), zh-Hant (cn), nl, pt, sv, da, nb (no), fi.

### Changed
- unified normal login and 2FA enrollment to use the same internal authentication mechanism.
- moved polling intervals and example-dashboard settings out of the main options page.
- updated all included translations for the revised options flow.

### Fixed
- stabilized entity IDs for the Fan Mode and Power Mode selects.
- fixed example-dashboard compatibility with newly created mode-select entities.
- fixed cache-pool and cache-disk key parsing.
- fixed incorrect assignment of cache disks to the wrong pool or cache device.
- fixed incorrect cache-device names, metadata, and device hierarchy caused by the parsing error.

### Notes
- two-factor authentication currently supports authenticator app codes only, Email-based 2FA codes are not supported.


## List of changes: v2026.08.1-beta1

> [!NOTE]
> This version comes with some changes to the dashboard. Please make sure you walk through the dashboard installation procedure again and replace both the code for the dashboard page as well as the code for the button_card_templates (code on the Wiki is already updates). Sorry for that, but as long as HA doesn't provide a mechanism for automatic dashboard updating, this is the only way how to do this.

### Detailed list of changes
---

- added per-disk firmware version and power-on count entities<br/>
  `usage:` filter entities for 'firm' or 'count'
- added per-disk S.M.A.R.T. entities: last run, last result, next run<br/>
  `usage:` filter entities for 'smart'
- added per-disk and per-pool IOPS and Utilization 0...100% (so far, we only had read / write rates)<br/>
  `usage:` filter entities for 'iops' or 'util'<br/>
  `reference / credits:` #239 / @WyriHaximus
- added per-job backup entities: one central entity with last result as state and a bunch of additional, very detailed attributes<br/>
  `usage:` filter entities for 'backup'; also see below<br/>
  `reference / credits:` #223 / @mattbue
- added 'Visit' button on device page<br/>
  `usage:` go to the HA device page (settings menu) and click the button to open the UGOS Web GUI<br/>
  `reference / credits:` #241 / @mattbue
- added new entity category `backup` to enable easier filtering for backup entities
- added per-disk support for stand-alone disks (now handled like any other disk)<br/>
  `usage:` go to 'devices and services', click the NAS configuration, then the new 'adopt' button; use the 'forget' button to remove those disks if you ever decide to put them into a pool / RAID<br/>
  `reference / credits:` #227 / @LainX84
- removed read / write rate from attributes in pool and disk summary entities (the stand-alone entities are still there; just removed the attributes from the summaries, as this was extremely increasing recorder database size and utilization)
- adjusted dashboard and button_card_templates for the new entities<br/>
  `usage:` make sure you update both page/view and button_card_templates:
- reworked text on entity filter box on the example dashboard - now showing total entities and filtered entities counts

> [!NOTE]
> **Update on the backup job entities:** As per [this](https://github.com/Tom-Bom-badil/home-assistant_ugreen-nas/discussions/223) feature request and following discussion, it seems to be that only backup jobs of the current user are listed. So, if you want to manage backup jobs from within HA, you will need to log on to the NAS with your dedicated HA-User and define the backup jobs by using this user account (not sure if this is a bug or a feature of UGOS). If you want to test this on your own: Define a backup job in the Web GUI as one user, log off, log on with another user account. The backup list will be empty for that other account.

<img alt="image1" src="images/10/2026-08-01_dashboard.png" />

### Useful: Card code for backup overview
---

The new _backup_ management feature comes with one entity per configured backup (click it, choose 'details' in the menu to see the attributes). Also, a new select has been added to select from all auto-detected backups, along with a 'start' and a 'stop' button.

As the current layout of the example dashboard is pretty much filled up, here a separate card that you can use on any other dashboard (yes, again it's quite a lot of code; I'll optimize it at a later stage):

<img alt="image1" src="images/10/2026-08-01_new_backup_jobs.png" />

<br/>**Installation:**
- make a new card on any dashboard
- choose 'Show code editor' (bottom left)
- delete the auto-generated code
- copy/paste the following code into the editor
- save, done

<details>
<summary>Click here to show / hide the card code - use the button to copy all at once</summary>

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
    - background: "#283235"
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
        - grid-template-areas: "\"backup_task\""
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
        - border-color: "#808080"
        - border-style: solid
        - border-width: 2px
        - color: white
        grid:
        - grid-template-areas: "\"i n\""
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

<br/>I'm currently developing an idea on how to place this on the example dashboard, too - but this will require a little more time, as it requires a major rework of the dashboard. This is likely something for v2026.09.
