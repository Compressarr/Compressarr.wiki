# Home Assistant Integration

Add a live stats card to your Home Assistant dashboard — current file, preset, progress%, CPU
usage, and queue position — updated automatically while Compressarr runs. This uses Home
Assistant's built-in REST sensor, not a custom integration or HACS add-on, so there's nothing
extra to install on the Home Assistant side.

This is entirely Home Assistant-side configuration — nothing needs to change in Compressarr
itself. Compressarr's `/api/run/status` endpoint (the same data the Monitor page polls) already
has everything a card needs, and it's reachable from any device on your LAN with no login
required, the same as the rest of the web UI.

## 1. Add the REST sensor

Add this to `configuration.yaml` (or wherever you keep `rest:` config, if you split your files
with `!include`):

```yaml
rest:
  - resource: http://COMPRESSARR_HOST:1212/api/run/status
    scan_interval: 15
    sensor:
      - name: "Compressarr Status"
        unique_id: compressarr_status
        value_template: >-
          {{ 'Running' if value_json.isRunning
             else 'Paused' if value_json.isPaused
             else 'Watching' if value_json.isMonitoring
             else 'Stopped' }}
        json_attributes_path: "$"
        json_attributes:
          - isMonitoring
          - isRunning
          - isPaused
          - laneDisplayName
          - fileName
          - presetName
          - fileIndex
          - fileTotal
          - progressPercent
          - progressFps
          - progressEta
          - cpuUsagePercent
          - secondsUntilNextRun
          - queueEtaText
```

Replace `COMPRESSARR_HOST` with the Compressarr machine's LAN IP or hostname, and `1212` with
your configured Web UI port if you changed it (Settings → Web UI → Port). `scan_interval: 15`
polls every 15 seconds — Compressarr's own Monitor page polls much faster than that, but a
15-30 second interval is plenty for a dashboard card and puts far less load on both ends.

## 2. Add the template sensors

The REST sensor above bundles everything into one entity's attributes. These template sensors
pull each stat out as its own entity, which is what the card below actually uses — individual
entities also show up nicely in history graphs, unlike attributes buried inside another sensor.

```yaml
template:
  - sensor:
      - name: "Compressarr Current File"
        unique_id: compressarr_current_file
        state: "{{ state_attr('sensor.compressarr_status', 'fileName') or 'Idle' }}"
        icon: mdi:movie-open-outline

      - name: "Compressarr Current Preset"
        unique_id: compressarr_current_preset
        state: "{{ state_attr('sensor.compressarr_status', 'presetName') or 'Idle' }}"
        icon: mdi:tune

      - name: "Compressarr Current Lane"
        unique_id: compressarr_current_lane
        state: >-
          {% if state_attr('sensor.compressarr_status', 'isRunning') %}
            {{ state_attr('sensor.compressarr_status', 'laneDisplayName') or 'Idle' }}
          {% else %}
            Idle
          {% endif %}
        icon: mdi:folder-play-outline

      - name: "Compressarr Progress"
        unique_id: compressarr_progress
        unit_of_measurement: "%"
        state_class: measurement
        state: "{{ state_attr('sensor.compressarr_status', 'progressPercent') | float(0) }}"
        icon: mdi:progress-clock

      - name: "Compressarr Encode Speed"
        unique_id: compressarr_fps
        unit_of_measurement: "fps"
        state_class: measurement
        state: "{{ state_attr('sensor.compressarr_status', 'progressFps') | float(0) }}"
        icon: mdi:speedometer

      - name: "Compressarr Queue Position"
        unique_id: compressarr_queue_position
        state: >-
          {{ state_attr('sensor.compressarr_status', 'fileIndex') | int(0) }} /
          {{ state_attr('sensor.compressarr_status', 'fileTotal') | int(0) }}
        icon: mdi:format-list-numbered

      - name: "Compressarr CPU Usage"
        unique_id: compressarr_cpu
        unit_of_measurement: "%"
        state_class: measurement
        state: "{{ state_attr('sensor.compressarr_status', 'cpuUsagePercent') | float(0) }}"
        icon: mdi:chip

      - name: "Compressarr Queue ETA"
        unique_id: compressarr_queue_eta
        state: >-
          {% set eta = state_attr('sensor.compressarr_status', 'queueEtaText') %}
          {% if eta is none %}
            Idle
          {% elif eta == 'Estimating' %}
            Estimating
          {% else %}
            {{ as_timestamp(eta) | timestamp_custom('%b %d, %I:%M %p') }}
          {% endif %}
        icon: mdi:clock-outline
```

After saving both blocks, restart Home Assistant (or use **Developer Tools → YAML** to reload
the REST and Template integrations individually instead of a full restart).

## 3. Add the dashboard card

Add a new card to your dashboard and switch it to YAML mode (or edit `ui-lovelace.yaml`
directly, if you manage your dashboard as YAML):

```yaml
type: vertical-stack
cards:
  - type: glance
    title: Compressarr
    entities:
      - entity: sensor.compressarr_status
        name: Status
      - entity: sensor.compressarr_current_lane
        name: Lane
      - entity: sensor.compressarr_cpu_usage
        name: CPU

  - type: entities
    title: Now Converting
    entities:
      - entity: sensor.compressarr_current_file
        name: File
      - entity: sensor.compressarr_current_preset
        name: Preset
      - entity: sensor.compressarr_queue_position
        name: Queue Position
      - entity: sensor.compressarr_queue_eta
        name: Completion ETA

  - type: gauge
    entity: sensor.compressarr_progress
    name: Progress
    min: 0
    max: 100
    severity:
      green: 50
      yellow: 20
      red: 0
```

All three card types (`glance`, `entities`, `gauge`) are built into Home Assistant — no HACS
cards needed.

## Notes

- When Compressarr is idle, File/Preset/Lane/Queue ETA all show **Idle** rather than a blank or
  "unknown" value — that's intentional, not a broken sensor. (If you edit these templates and are
  tempted to fall back to the literal text "None" instead: don't — Home Assistant specially
  detects a template that renders to exactly that string and treats it as an accidental leak of
  Python's `None`, showing the sensor as **Unknown** instead of actually displaying "None.")
- `queueEtaText` isn't pre-formatted text despite the name — it's `null` (nothing queued),
  the literal string `"Estimating"` (queued, but not enough throughput data yet), or a raw ISO
  8601 timestamp once Compressarr can project a completion time. The Queue ETA sensor's template
  above handles all three and formats the timestamp case into something readable.
- `laneDisplayName` reflects the *last* lane that ran, not necessarily the one running right now
  — Compressarr doesn't clear it between passes. The Current Lane sensor above only shows it
  while `isRunning` is true, falling back to "Idle" otherwise.
- The REST endpoint has no authentication, matching the rest of Compressarr's web UI — anyone
  who can reach `COMPRESSARR_HOST:1212` on your network can read this same status data. Fine for
  a typical home LAN; keep that in mind if Home Assistant is reaching across a more open network.
- This only reads data — nothing here can start, stop, or change anything in Compressarr. If you
  want Home Assistant to be notified the moment a run finishes (rather than polling), that's a
  separate, simpler setup: add a **Generic Webhook** notification channel in Compressarr pointed
  at a Home Assistant `webhook` automation trigger — see
  **[Configuring Notifications](Configuring-Notifications)**.

## What's next

Back to **[Settings Reference](Settings-Reference)**, or see
**[Configuring Notifications](Configuring-Notifications)** for push-based alerts instead of a
polled dashboard card.
