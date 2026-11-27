# OsmoBuddy

OsmoBuddy is an open-source RO/DI (Reverse Osmosis / Deionization) monitor and controller for reef aquariums. It is built around an ESP32 and [ESPHome](https://esphome.io/), and feeds into [Home Assistant](https://www.home-assistant.io/) for dashboards, automations, and alerting.

For the full design story — including installation photos, parts sources, and discussion with other reefers — see the Reef2Reef thread:

**[osmoBuddy: RO/DI monitor and controller (reef2reef.com)](https://www.reef2reef.com/threads/osmobuddy-ro-di-monitor-and-controller.1078681/)**

## What it does

OsmoBuddy **monitors**:

- **Flow rate** from an inline impeller flow sensor (post-filter in the reference install)
- **Up to three pressures** from 0–5 V pressure transducers. In the reference install:
  - pre-filter (before the sediment / carbon blocks)
  - post-filter (membrane inlet)
  - RO storage tank line pressure
  — the display shows the pressure drop across the filter blocks, so it's obvious when they clog.
- **Up to three switches** (e.g. float switches on a salt-mix / ATO reservoir)

And **controls**:

- **Up to four 24 V valves or relays.** In the reference install these drive:
  - the **main water inlet valve** (a direct-acting non-diaphragm solenoid — this is the one that must not fail, so a reliable valve is used here)
  - a **flush valve** bridged across the flow restrictor to flush the RO membrane
  - (spare) a salt-mix reservoir refill solenoid
- **One on-board dry-contact relay** for signaling other controllers — for example, an **Apex** switch input used to gate automatic water change pumps (e.g. preventing AWC pumps from running after a salt-mix refill until salt has been added manually).

### Control logic

The stock firmware implements automatic pressure-based water production:

1. When storage-tank pressure drops below the **Turn On Pressure** setpoint, both the inlet and flush valves open — a **pre-flush** at startup.
2. After ~30 s the flush valve closes and the membrane starts producing water into the tank.
3. When tank pressure reaches the **Turn Off Pressure** setpoint, the flush valve re-opens for a **post-flush**.
4. After ~30 s the inlet valve closes; the flush valve stays open for a few more seconds to bleed off pressure, then closes.

It also supports a salt-mix fill with a high-float safety cutoff, and a dry-contact signal out to an external controller.

The salt fill also has a time limit, in case the high float sticks or comes unplugged. **Salt Fill Timeout** (default 240 min) closes the valve and sets the **Salt Fill Timed Out** alarm. Set it from your own fill times: the reference barrel (about 20 gal) fills in 2.4–2.9 h.

> TDS measurement is **not** on this revision — it's planned for a future spin.

## Features

- ESP32-C3 Wi-Fi MCU running ESPHome
- ADS1115 16-bit ADC — 3 channels for 0–5 V pressure transducers
- Pulse-counter flow totalizer with persistent state across reboots
- PCA9554 I/O expander driving solenoid / relay outputs through a high-side driver
- On-board signal relay for dry-contact output to Apex or similar
- 1.3" SH1106 128×64 OLED for live local status (pressures, state, totalizer)
- Rotary encoder with push-button for local UI
- CAN transceiver (TCAN1044) for future expansion
- USB-C for flashing / debug
- 12 V DC input with on-board 5 V and 3.3 V rails

## Reference parts

| Part | Source |
|------|--------|
| 24 V flush valve | AliExpress |
| 24 V main inlet valve | McMaster-Carr [5489T413](https://www.mcmaster.com/5489T413/) |
| Pressure transducers | 1/8" NPT, 100 PSI, 0–5 V, stainless — Amazon |
| Flow sensor | Inline impeller type — Amazon |

## Repository layout

| Path | Contents |
|------|----------|
| `osmobuddy.yaml` | ESPHome firmware configuration |
| `osmobuddy-schematics.pdf` | Rendered schematic |
| `gerber/osmobuddy_v1/` | Gerber files for PCB fabrication |
| `bom/` | Bill of Materials (CSV) |
| `pnp/` | Pick-and-place files for assembly |
| `3d/` | Enclosure, wall mount, knob, and pump-switch add-on (Inventor, STL, 3MF) |
| `LICENSE` | Apache License 2.0 |

## Firmware

The firmware is a single ESPHome configuration (`osmobuddy.yaml`). To flash:

1. Install [ESPHome](https://esphome.io/).
2. Create a `secrets.yaml` alongside `osmobuddy.yaml` with your Wi-Fi credentials:
   ```yaml
   wifi_ssid: "your-ssid"
   wifi_password: "your-password"
   ```
3. Compile and upload:
   ```bash
   esphome run osmobuddy.yaml
   ```

Once connected, OsmoBuddy appears in Home Assistant via the ESPHome integration and exposes all sensors, switches, and the `Turn On Pressure` / `Turn Off Pressure` / `Force Off` controls.

### Screen saver

OLEDs burn in, and a screen that shows the same pressures for two years does. The display therefore stays dark when idle. It stays on while the unit runs (pump, inlet, flush or salt fill on) and for 60 seconds after, and wakes for 60 seconds when the knob is turned or pressed. The first touch on a dark screen only wakes it.

### Salt mix menu

The rotary encoder (A = IO4, B = IO10) and its push switch (IO9) drive a small menu for a saltwater mixing station. Its items follow the barrel cycle: **Fill barrel**, **Stop fill**, **Salt added: mix**, **Stop mix** and **Salt mix OK**. The menu shows three at a time and opens on the one the current stage waits for. Turning or pressing the knob opens it; **holding the knob for 1.5 s** sends the selected item; a short click closes it; it closes on its own after 15 s. A press that opens the menu never sends anything.

IO9 is the ESP32-C3's BOOT pin: holding the knob down while the board powers up starts the bootloader instead of the firmware.

OsmoBuddy only *asks*; Home Assistant decides. Each choice arrives as an event on the `Salt mix control` event entity, with `event_type` set to `fill_start`, `fill_stop`, `salt_added`, `stop_mix` or `salt_ok`. An automation maps these to whatever runs your barrel. **Stop fill** also closes the salt-fill valve on the board, and **Salt mix OK** also pulses the relay, so both work without Home Assistant. **Fill barrel** goes only through Home Assistant, which should refuse it unless water changes are held, so the pumps cannot draw unmixed water. **Salt added** means the salt is in: record it and start the mix.

```yaml
triggers:
  - trigger: state
    entity_id: event.osmobuddy_test_salt_mix_control   # device name in osmobuddy.yaml
conditions:
  # ignore the state the entity restores when the device reconnects
  - condition: template
    value_template: >
      {{ trigger.to_state.state not in ['unknown', 'unavailable']
         and trigger.from_state.state != 'unavailable' }}
actions:
  - choose:
      - conditions: "{{ trigger.to_state.attributes.event_type == 'fill_start' }}"
        sequence: [{ action: script.salt_fill_start }]
      - conditions: "{{ trigger.to_state.attributes.event_type == 'fill_stop' }}"
        sequence: [{ action: script.salt_fill_stop }]
      - conditions: "{{ trigger.to_state.attributes.event_type == 'salt_added' }}"
        sequence: [{ action: script.salt_added }]   # record it, start the mix
      - conditions: "{{ trigger.to_state.attributes.event_type == 'stop_mix' }}"
        sequence: [{ action: script.salt_mix_stop }]
      - conditions: "{{ trigger.to_state.attributes.event_type == 'salt_ok' }}"
        sequence: [{ action: script.salt_mix_confirm }]
```

The display and the status light read two Home Assistant sensors, named by the `salt_stage_entity` and `salt_minutes_entity` substitutions at the top of `osmobuddy.yaml`:

| Sensor | Value | What OsmoBuddy does |
|--------|-------|---------------------|
| stage (`sensor.salt_mix_stage`) | `refill` — water changes held, barrel low or not refilled since | large blinking **FILL BARREL** prompt, even on the dark screen; the status light flashes every 2 s; the menu opens on **Fill barrel** |
| | `filling` — the salt-fill valve is open | the screen stays on and shows `SF`; the menu opens on **Stop fill** |
| | `add_salt` — refilled, no mix since | large blinking **ADD SALT** prompt; the status light blinks 1 s on, 1 s off; the menu opens on **Salt added: mix** |
| | `mixing` | shows `MIX 123m`; the menu opens on **Stop mix** |
| | `test` — mix finished, water changes held until someone tests salinity | large blinking **TEST SALT** prompt, even on the dark screen; the status light blinks at 1 Hz; the menu opens on **Salt mix OK** |
| | `ready` | nothing |
| minutes (`sensor.salt_mix_minutes_left`) | minutes left in the mix | used in `MIX 123m` |

Both are ordinary template sensors in Home Assistant. If they don't exist the menu still sends its events and the status line stays blank.

After **Salt mix OK** in the `test` stage, the screen shows "OK sent / waiting for Apex" and the status light goes dark until the stage changes, then "Hold cleared" (or "Not cleared"). If nothing changes within 30 s, the TEST SALT prompt returns. Home Assistant learns of the change only when it next reads the controller, which can take some seconds. Without this message, the prompt would keep blinking in that gap, and the first press would look as if it had failed.

**Salt mix OK over the relay.** Choosing Salt mix OK also closes the on-board relay for 5 seconds, so a controller can see the confirmation without Home Assistant. In the reference install the relay is wired to an Apex switch input (named `OsmoOK`), and a latching virtual output holds the water-change pumps off until the mix is confirmed:

```
SaltHold (virtual output, no Set line, so it latches):
  If Output SaltOK = ON Then OFF     <- confirmation from Home Assistant
  If OsmoOK CLOSED Then OFF          <- confirmation from OsmoBuddy's relay
  If FloatL CLOSED Then ON           <- mixing barrel low: hold
  If Output SaltMix = ON Then ON     <- still mixing: hold
each water-change pump:
  If Output SaltHold = ON Then OFF
```

The later lines win, so a confirmation is ignored while the barrel is low or a mix is running. The relay is never latched or restored on at boot: a relay stuck closed would clear the hold as soon as the barrel refilled with unmixed water.

## Manufacturing

The `gerber/`, `bom/`, and `pnp/` directories contain what's needed to order assembled boards from JLCPCB, PCBWay, or similar. The enclosure in `3d/` is designed for FDM 3D printing.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
