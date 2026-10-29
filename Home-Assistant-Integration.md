# Home Assistant Integration

Add a live stats card to your Home Assistant dashboard (current file, profile, progress, speed, CPU and the queue's projected finish) and, if you like, let Home Assistant **hold the
queue** while the TV is on so a conversion never competes with movie night. This uses Home Assistant's built-in REST sensor and REST command, not a custom integration or a HACS
add-on, so there is nothing extra to install on the Home Assistant side.

It talks to Compressarr's **Automation API** (`/api/v1`), which is built for this: its answers are stable (every field name is fixed by Compressarr's tests, so an update cannot rename
one under your automation) and it is protected by an **API key**, like Sonarr's and Radarr's.

## 0. Get your API keys

Open **Settings > Security** in Compressarr. Under **Automation API** there are two keys, each shown in full with **Copy** and **Regenerate**:

- **API Key** can read everything *and* act (hold the queue, run now, pause, change the schedule). Use it only for the calls that change something.
- **Read-only API Key** can only read. Use it for the dashboard sensors.

Put them in Home Assistant's `secrets.yaml` so they stay out of your configuration:

```yaml
compressarr_read_key: cmpk_...your read-only key...
compressarr_control_key: cmpk_...your API key...
```

You can check a key from any computer first: `curl -H "X-Api-Key: <key>" http://COMPRESSARR_HOST:1212/api/v1/whoami` answers with the key's name, its scope and the Compressarr
version. A wrong key is slowed down (five wrong tries lock that address out for a minute). **Regenerate** replaces one key and the old one stops working at once, so update
`secrets.yaml` afterwards. Both keys are in your Compressarr backups, so a restore brings back the keys Home Assistant already has.

> [!NOTE]
> Home Assistant does **not** need the web login: `/api/v1` is only ever opened with a key, whatever address the request comes from. The web login (Settings > Security >
> Authentication) is for people using the web interface from outside your own network.

## 1. Add the REST sensor

Add this to `configuration.yaml` (or wherever you keep `rest:` config, if you split your files with `!include`):

```yaml
rest:
  - resource: http://COMPRESSARR_HOST:1212/api/v1/status
    headers:
      X-Api-Key: !secret compressarr_read_key
    scan_interval: 15
    sensor:
      - name: "Compressarr Status"
        unique_id: compressarr_status
        value_template: >-
          {{ 'Held' if value_json.hold
             else 'Running' if value_json.running
             else 'Paused' if value_json.paused
             else 'Watching' if value_json.monitoring
             else 'Stopped' }}
        json_attributes_path: "$"
        json_attributes:
          - monitoring
          - running
          - paused
          - current
          - hold
          - queue
          - schedule
          - secondsUntilNextRun
          - cpuPercent
```

Replace `COMPRESSARR_HOST` with the Compressarr machine's LAN IP or hostname, and `1212` with your configured port if you changed it (Settings > Host > Port). `scan_interval: 15`
polls every 15 seconds. Compressarr's own Monitor page polls much faster than that, but 15 to 30 seconds is plenty for a dashboard card and puts far less load on both ends.

## 2. Add the template sensors

The REST sensor bundles everything into one entity's attributes. These template sensors pull each stat out as its own entity, which is what the card below uses (individual entities
also show up nicely in history graphs, unlike attributes buried inside another sensor).

```yaml
template:
  - sensor:
      - name: "Compressarr Current File"
        unique_id: compressarr_current_file
        state: "{{ (state_attr('sensor.compressarr_status', 'current') or {}).get('file') or 'Idle' }}"
        icon: mdi:movie-open-outline

      - name: "Compressarr Current Profile"
        unique_id: compressarr_current_profile
        state: "{{ (state_attr('sensor.compressarr_status', 'current') or {}).get('preset') or 'Idle' }}"
        icon: mdi:tune

      - name: "Compressarr Current Lane"
        unique_id: compressarr_current_lane
        state: "{{ (state_attr('sensor.compressarr_status', 'current') or {}).get('lane') or 'Idle' }}"
        icon: mdi:folder-play-outline

      - name: "Compressarr Progress"
        unique_id: compressarr_progress
        unit_of_measurement: "%"
        state_class: measurement
        state: "{{ (state_attr('sensor.compressarr_status', 'current') or {}).get('progressPercent', 0) | float(0) }}"
        icon: mdi:progress-clock

      - name: "Compressarr Encode Speed"
        unique_id: compressarr_fps
        unit_of_measurement: "fps"
        state_class: measurement
        state: "{{ (state_attr('sensor.compressarr_status', 'current') or {}).get('fps', 0) | float(0) }}"
        icon: mdi:speedometer

      - name: "Compressarr File"
        unique_id: compressarr_file_position
        state: >-
          {% set c = state_attr('sensor.compressarr_status', 'current') %}
          {{ (c.fileIndex ~ ' / ' ~ c.fileTotal) if c else 'Idle' }}
        icon: mdi:format-list-numbered

      - name: "Compressarr Files Waiting"
        unique_id: compressarr_files_waiting
        state: "{{ (state_attr('sensor.compressarr_status', 'queue') or {}).get('pending', 0) | int(0) }}"
        icon: mdi:tray-full

      - name: "Compressarr CPU Usage"
        unique_id: compressarr_cpu
        unit_of_measurement: "%"
        state_class: measurement
        state: "{{ state_attr('sensor.compressarr_status', 'cpuPercent') | float(0) }}"
        icon: mdi:chip

      - name: "Compressarr Queue ETA"
        unique_id: compressarr_queue_eta
        state: >-
          {% set q = state_attr('sensor.compressarr_status', 'queue') or {} %}
          {% if q.get('etaState') == 'projected' %}
            {{ as_timestamp(q.get('eta')) | timestamp_custom('%b %d, %I:%M %p') }}
          {% elif q.get('etaState') == 'estimating' %}
            Estimating
          {% elif q.get('etaState') == 'held' %}
            Held
          {% else %}
            Idle
          {% endif %}
        icon: mdi:clock-outline
```

After saving both blocks, restart Home Assistant (or use **Developer Tools > YAML** to reload the REST and Template integrations individually instead of a full restart).

## 3. Add the dashboard card

Add a new card to your dashboard and switch it to YAML mode (or edit `ui-lovelace.yaml` directly, if you manage your dashboard as YAML):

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
      - entity: sensor.compressarr_current_profile
        name: Profile
      - entity: sensor.compressarr_file_position
        name: File of this pass
      - entity: sensor.compressarr_files_waiting
        name: Files waiting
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

All three card types (`glance`, `entities`, `gauge`) are built into Home Assistant; no HACS cards needed.

## 4. Hold the queue from Home Assistant (optional)

This is the part that needs the **API Key** (control), not the read-only one. A **hold** stops any new file from starting (the file being encoded finishes, unless you ask for it to be
frozen too), it survives a restart of Compressarr, and it lapses by itself at an end time if you give one. It shows on the Monitor ("Held", with your reason and a **Release hold**
button), in the top bar and in the run log.

```yaml
rest_command:
  compressarr_hold:
    url: http://COMPRESSARR_HOST:1212/api/v1/hold
    method: POST
    headers:
      X-Api-Key: !secret compressarr_control_key
      Content-Type: application/json
    payload: '{"reason": "{{ reason | default("Home Assistant") }}", "suspendCurrent": {{ (suspend | default(false)) | lower }}}'
  compressarr_release:
    url: http://COMPRESSARR_HOST:1212/api/v1/hold
    method: DELETE
    headers:
      X-Api-Key: !secret compressarr_control_key
```

And an automation that holds while the living-room TV is playing and releases when it stops:

```yaml
automation:
  - alias: "Compressarr: hold during movie night"
    trigger:
      - platform: state
        entity_id: media_player.living_room_tv
        to: "playing"
    action:
      - service: rest_command.compressarr_hold
        data:
          reason: "Movie night"

  - alias: "Compressarr: release after movie night"
    trigger:
      - platform: state
        entity_id: media_player.living_room_tv
        from: "playing"
        for: "00:10:00"
    action:
      - service: rest_command.compressarr_release
```

Add `suspend: true` to the first `data:` to also freeze the file being encoded (it carries on when the hold is released). Holding again just updates the hold in force, so an automation can
assert it as often as it likes. The same key can also run a pass now, pause and resume, start and stop monitoring and change the schedule; see the full list of calls on the
**[API and Automation](API-and-Automation)** page. A Read-only key is refused (403) on every call that changes something.

## Notes

- When Compressarr is idle, File/Profile/Lane/Queue ETA all show **Idle** rather than a blank or "unknown" value; that is intentional, not a broken sensor. (If you edit these templates and
  are tempted to fall back to the literal text "None" instead: don't. Home Assistant specially detects a template that renders to exactly that string and treats it as an accidental leak of
  Python's `None`, showing the sensor as **Unknown**.)
- `queue.etaState` says how to read `queue.eta`: `none` (nothing queued), `estimating` (queued, but not enough speed data yet), `projected` (`eta` is an ISO 8601 time with the server's UTC
  offset) or `held` (a hold is in force, so there is no projection).
- `current` is `null` between files; the card above shows **Idle** for it. Times such as `runStartedAt` and `hold.until` carry the Compressarr computer's UTC offset.
- **From outside your network** (Home Assistant on another site, or reached over a VPN): the API key still works from anywhere `COMPRESSARR_HOST:1212` can be reached, but Compressarr is not
  built to sit open on the internet. Put it behind a VPN such as Tailscale or WireGuard rather than forwarding the port. If you use Tailscale, tick **Treat Tailscale and carrier-grade NAT addresses (100.64.0.0/10) as local**
  in Settings > Security so your own devices there are treated like your LAN.
- **Allowed Hosts:** if you filled in Settings > Host > Allowed Hosts, use one of the names listed there in `COMPRESSARR_HOST`; any other name gets a 400 answer.
- The older `/api/run/status` address (the data the Monitor page polls) still answers from your own network, but it belongs to the web interface, can change between versions, and wants a
  web sign-in from outside your network. Use `/api/v1/status` with a key instead.
- If you want Home Assistant to be told the moment a run finishes (rather than polling), that is a separate, simpler setup: add a **Generic Webhook** notification channel in Compressarr
  pointed at a Home Assistant `webhook` automation trigger. See **[Configuring Notifications](Configuring-Notifications)**.

## What's next

Back to **[Settings Reference](Settings-Reference)**, or see **[Configuring Notifications](Configuring-Notifications)** for push-based alerts instead of a polled dashboard card.
