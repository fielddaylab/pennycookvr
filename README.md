# pennycookvr


## OGD 1.0 Telemetry Schema

This game logs through `com.fieldday.opengamedata-unity` **3.0.0-rc1** using OpenGameData
**event schema v1.0**. The endpoint and schema version are inherited from the logging module and
are not set by the game.

### Elements sent on every event

| element | source | notes |
|---|---|---|
| `game_id` | module | `PENNYCOOK` |
| `session_id`, `player_id`, `instance_id` | module | upload header |
| `timestamp` | module | local time with UTC offset |
| `game_time` | module | seconds since session start |
| `session_sequence_index` | module | monotonic per session |
| `source_version`, `game_version` | module | application version |
| `schema_version` | module | 1.0 |
| `log_version` | game | `4` |
| `condition` | module | build branch |
| `platform` | module | OS, device model, Unity version |
| `event_name` | game | the game-specific name, unchanged |
| **`event_id`** | game | **standard catalog code (see below)** |
| `event_data` | game | per-event payload, unchanged |
| **`game_state`** | game | see below |
| **`game_segment`** | game | see below |
| **`player_history`** | game | upload header, once per request |

### `event_id`

Every logging call site now passes a reserved code from the OpenGameData event catalog
(`opengamedata/ogd-standards` -> `events/0004_catalog.md`), referenced through the generated
`OGD.OGDEvents` constants rather than as a bare integer. Events previously logged by name only were
sent with the standard's `9999` ("logged without an event id"); `event_name` is unchanged, so no
existing query breaks.

#### Event code mapping (pennycookvr)

| event_name | event_id | catalog type |
|---|---|---|
| `session_start` | 1100 | SessionStarted |
| `device_identifier` | 1104 | SessionReset |
| `game_start` | 1000 | ApplicationLaunched |
| `headset_on` / `headset_off` | 1002 / 1003 | App Foregrounded / Backgrounded |
| `day_begin` / `day_complete` | 3100 / 3101 | Start / EndSegmentLevel |
| `level_complete` | 3101 | EndSegmentLevel |
| `margo_task_completed` / `tag_task_completed` | 3201 | EndSegmentQuestObjective |
| `dialog_audio_start` / `dialog_audio_end` | 2110 / 2111 | Start / CompleteDialog |
| `joystick_navigate` | 4400 | StartMovement |
| `joystick_rotate` / `walk_to_warp_point` | 4404 | SetDestination |
| `warp_to_point` / `teleport_from_invalid_location` | 4405 | SnapToLocation |
| `grab_gesture` / `object_grabbed` | 4100 | PickUpObject |
| `grab_workbench_handle` | 4100 | PickUpObject |
| `release_gesture` / `object_released` | 4101 | PlaceObjectValid |
| `place_tag` / `dock_margo` / `case_relocated` | 4101 | PlaceObjectValid |
| `release_workbench_handle` | 4101 | PlaceObjectValid |
| `remove_tag` | 4103 | RemoveObject |
| `object_scanned` | 4204 | InspectObject |
| `gaze_object_begin` / `gaze_object_end` | 4204 | InspectObject |
| `trigger_scan` / `trigger_image_capture` | 4205 | UseObject |
| `click_margo_sync` / `tent_door_opened` / `tent_door_closed` | 4202 | ActivateObject |
| `switch_margo_mode` | 4708 | SwitchView |
| `margo_task_assigned` / `tag_task_assigned` | 4600 | Assign |
| `penguin_counted` | 7122 | UpdateCounter |
| `margo_tooltip_displayed` / `margo_tooltip_hidden` | 7500 / 7501 | Display / HideInterfaceElement |
| `object_highlighted` / `object_unhighlighted` | 7400 / 7401 | Reveal / ConcealInformation |

### `game_state` (per event, unchanged from the 1.0 migration)

```json
{
  "seconds_from_launch": 183.442,
  "day": 3,
  "location": "OUTSIDE",
  "pos": "[1.200,0.000,3.400]",
  "rot": "[0.000,0.707,0.000,0.707]",
  "margo_mode": "SCANNER"
}
```

### `game_segment` (per event, NEW)

```json
{ "task": "t_scan_12" }
```

Only the active task id. `day` and `margo_mode` are deliberately **not** repeated here — both are
already per-event in `game_state`, and duplicating them measured +9.3% for no new information.

### `player_history` (upload header, once per request, NEW)

```json
{ "sessions": 2, "days_done": 2, "tagged_total": 46 }
```

### Measured data cost

Serializer-accurate computation (not a runtime capture) over a 710-event representative session:
baseline 442,606 B -> enriched 485,850 B = **+9.77%**, inside the 20% budget.
`event_id` contributes **+0.00%** because the baseline already sent `"event_id":9999`.
The fuller `{day, task, mode}` segment was measured at +19.09% and rejected as duplicative.
