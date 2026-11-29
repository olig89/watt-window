<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/olig89/watt-window/main/custom_components/watt_window/brand/dark_logo.png">
    <img alt="Watt Window" src="https://raw.githubusercontent.com/olig89/watt-window/main/custom_components/watt_window/brand/logo.png" height="72">
  </picture>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=olig89&repository=watt-window&category=integration"><img alt="Home Assistant Marketplace, custom repository" src="https://img.shields.io/badge/HA%20Marketplace-custom-41BDF5"></a>
  <a href="https://github.com/olig89/watt-window/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/olig89/watt-window?color=13917A"></a>
  <img alt="Home Assistant 2026.9 or later" src="https://img.shields.io/badge/Home%20Assistant-2026.9%2B-18BCF2">
  <a href="https://github.com/olig89/watt-window/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/olig89/watt-window/actions/workflows/tests.yml/badge.svg"></a>
</p>

Finds the cheapest hours to run things in Home Assistant, using Nord Pool spot prices, your own tariff, and an optional solar forecast. Set-up asks for as little as possible; you add detail later, when you have it.

Each block of cheap hours it finds is a **Watt Window**. You choose the Watt Window lengths (1, 2 and 4 hours by default, plus any lengths you add). For each one, Watt Window tells you when the cheapest block starts and gives you a sensor that is **on** while that block is running. Point your automations at those sensors to start the dishwasher, washing machine, heat pump boost, car or battery charging, and so on.

Watt Window never switches anything itself. It only provides sensors, so your automations stay in charge.

## What it takes into account

- **Spot prices** from the built-in [Nord Pool](https://www.home-assistant.io/integrations/nordpool/) integration, at 15-minute resolution. Tomorrow's prices are fetched once they are published, usually early afternoon.
- **Your tariff:** a network rate that can be flat, day/night, or day/night with winter peaks (Estonia's Võrk 5), plus supplier margin, other per-kWh charges and VAT. Presets for Elektrilevi Võrk 1, 2, 4 and 5 are included. Anyone else can enter their own rates.
- **Public holidays** for day/night tariffs that charge the night rate on holidays, from your country code.
- **Solar (optional)**, two ways:
  - **Estimate it for me** (free, no account): Watt Window turns [Open-Meteo](https://open-meteo.com/)'s sunlight forecast into expected output. It needs one number to start, your total panel size in kWp, and assumes a south-facing roof at 35°. On the Settings tab you can add each roof plane with its own size, direction and tilt whenever you know them. Weather data by Open-Meteo.com, CC BY 4.0.
  - **Forecast.Solar**, if you already use Home Assistant's [Forecast.Solar](https://www.home-assistant.io/integrations/forecast_solar/) integration.

  Either way, your panels first cover your typical house load. Any spare output then covers the load you want to run. What that share costs depends on one setting, **My system sends spare power to the grid**: if it does, using spare solar costs the export price you'd otherwise have earned; if your inverter holds the panels back instead ("zero export"), spare solar would simply be lost, so using it is free. So a sunny midday beats a cheap night only when it really is cheaper.

When prices are flat for a while (common at night, or on a day/night tariff at weekends), several Watt Windows can start at the same time: ties go to the earliest start. The sidebar page then says how late you could start for the same price, and the `latest_same_price_start` attribute lets an automation use that.

Each length also gets a cheapest **daytime** and cheapest **overnight** window, for jobs that must happen in one or the other. The day runs 08:00-20:00 by default (change it on the Settings tab); a window is searched in the current day or night if enough of it is left, otherwise in the next one.

**How far ahead it can see:** only as far as prices are published. Nord Pool's day-ahead auction closes at 12:00 CET and prices appear at about 12:45 CET for the next day (midnight to midnight CET). So from early afternoon you can see to the end of tomorrow; in the morning, only to the end of today. The page says when the next prices are due, and the daytime/overnight sensors have a `settled` attribute that stays `false` while part of their period isn't priced yet.

Watt Window reads prices through the Nord Pool integration's own price service, not its entities, so it doesn't matter what your Nord Pool sensors are called. If you have more than one Nord Pool setup, you pick which one (and which area) during setup.

Once a window has started, it stays put. A price update mid-window will not move it.

## Install

1. [Open Watt Window in your Home Assistant Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=olig89&repository=watt-window&category=integration). Before Home Assistant 2026.11, in HACS open the menu (⋮) → **Custom repositories** and add `https://github.com/olig89/watt-window` with type **Integration**.
2. Download **Watt Window** (in HACS, search for it: the main list only shows what you've already downloaded) and restart Home Assistant.
3. Make sure **Nord Pool** is set up (Settings → Devices & services → Add integration → Nord Pool). Set up **Forecast.Solar** too if you have panels.
4. Add the **Watt Window** integration: price area and tariff preset, tariff details, then two questions you can skip: solar panels ("estimate it for me" needs only your panel size) and home battery.

**Nord Pool is required** (it's where the prices come from). Solar and battery are optional and can be turned on or off later under **Configure**.

**Watt Window** then appears in the sidebar (admins only).

## Updates

The Marketplace (or HACS) shows an update when a new release is published. Download it and restart Home Assistant.

## The sidebar page

- **Overview:** the price now; a **Solar** switch next to the Watt Windows heading (turn it off and the Watt Windows, their sensors and the chart all use grid prices only, while your solar setup is kept; a Battery switch sits beside it for later); a card per Watt Window length with its start time, what waiting for it saves against starting now (for your appliance's watts), its daytime (sun) and overnight (moon) versions, and details you can fold away; and a chart of every published price, coloured by how it compares with your last 30 days (yellow where your solar covers the load, then cheaper, usual and dearer), with the solar forecast as a line, a lane per Watt Window underneath and its explanation behind the same fold-out button.
- **Settings:** window lengths, your day hours (a slider with a handle for when the day starts and one for when it ends), your solar setup, home battery, appliance watts, and your tariff rates. Changes apply straight away.

To change the tariff type (for example moving from a flat rate to day/night) or the solar forecast, use **Settings → Devices & services → Watt Window → Configure**.

## Dashboard card

Watt Window brings its own card and adds it to your dashboard resources itself (if you keep resources in YAML, add `/watt_window_static/watt-window-card.js` as a `module` resource). To use it, edit a dashboard, add a card and pick **Watt Window** (or add `type: custom:watt-window-card` in YAML).

It shows a bar per hour of published prices, coloured by how that hour compares with your last 30 days: yellow where it's cheaper because of solar (a solid bar for the estimated price once your forecast solar covers part of the load, with a line above it at the grid price), then green (cheaper: the cheapest quarter of hours), blue (usual) and coral (dearer: the most expensive quarter). Under the chart is a lane per appliance with its cheapest start, its end and its average price, so anyone in the house can see when to start the dishwasher or the washing machine.

```yaml
type: custom:watt-window-card
title: Cheapest time to start   # "" hides the header
windows:                        # leave out for every Watt Window length
  - 120                         # cheapest 2 hours at any time
  - minutes: 210                # a length Watt Window isn't set up for is worked out by the card
    icon: mdi:dishwasher        # shown instead of the length
    name: Dishwasher
    period: overnight           # any (default), daytime or overnight (lengths set up in Watt Window only)
    color: "#5b8fd1"
day_start: "07:00"              # show a fixed day from 07:00 to 07:00 (leave out for a rolling view)
day_hours: 24                   # length of that day; lanes only look inside it
hours_back: 1                   # rolling view: past hours kept on the chart
hours_ahead: 24                 # rolling view: leave out for every published price
chart_height: 110               # price plot height in px
bar_minutes: 60                 # 15 for a bar per quarter-hour
history_days: 30                # how far back cheap and dear are judged
band_colors:                    # any of solar, cheap (cheaper), usual, pricey (dearer)
  usual: "#a9c6e8"
grid_line_color: "#d18b00"      # the line marking the grid price over a solar hour
lane_labels: times              # or none
show_legend: true
```

With `day_start`, hours of that day without prices yet show an outline and when the next prices arrive. Until there are three days of price history the colours compare the published prices with each other instead.

On a colour e-ink screen rendered through the Puppet app the soft colours come out dithered, which reads well from a distance. A theme with a pure white background and black text keeps the rest of the page from speckling.

## Entities

| Entity | What it is |
|---|---|
| `sensor.watt_window_price_now` | Delivered import price now, per kWh. Attributes: tariff period, spot price, when prices are known until |
| `sensor.watt_window_export_price_now` | What exporting a kWh earns now |
| `sensor.watt_window_price_now_after_solar` | Cost of running your load now, after the solar forecast |
| `sensor.watt_window_solar_forecast_now` | Forecast solar output now, W (only with solar) |
| `sensor.watt_window_cheapest_<length>_window` | Start of the cheapest window of that length. Attributes: `end`, `average_price`, `average_import_price`, `solar_share`, `estimated_cost`, `latest_same_price_start` |
| `binary_sensor.watt_window_in_cheapest_<length>_window` | On while that window is running |
| `sensor.watt_window_cheapest_daytime_<length>_window`, `..._overnight_...` | The same, within the day or the night. Extra attributes: `period_start`, `period_end` |
| `binary_sensor.watt_window_in_cheapest_daytime_<length>_window`, `..._overnight_...` | On while that window is running |

`<length>` is written like `1_h`, `1_5_h` or `45_min`.

## Example: start the dishwasher in the cheapest 2 hours

```yaml
automation:
  - alias: Dishwasher in the cheapest 2 hours
    triggers:
      - trigger: state
        entity_id: binary_sensor.watt_window_in_cheapest_2_h_window
        to: "on"
    conditions:
      - condition: state
        entity_id: input_boolean.dishwasher_loaded
        state: "on"
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.dishwasher_remote_start
      - action: input_boolean.turn_off
        target:
          entity_id: input_boolean.dishwasher_loaded
```

## Action: find a window on request

`watt_window.find_window` finds the cheapest window of any length, right now, and hands it back as response data. It suits appliances with their own delay timer: one button works out the delay and sets it, so nothing has to stay running in Home Assistant.

| Field | |
|---|---|
| `duration` | How long the programme runs, e.g. `"03:30:00"` (15 min to 24 h) |
| `start_after` | Optional. Don't start before this |
| `start_by` | Optional. Start no later than this |
| `finish_by` | Optional. Be finished by this, e.g. `"07:00"` for clean dishes in the morning |
| `watts` | Optional. Average draw while running; decides how much solar can cover. Defaults to the appliance power on the Settings tab |

A time of day means its next occurrence (at 21:00, `"07:00"` is tomorrow morning); a full date-time also works. The response has `found`, `start`, `end`, `starts_in_seconds`, `starts_in_minutes`, `latest_same_price_start`, `average_price`, `estimated_cost`, `start_now_cost`, `saving` (vs starting now) and `settled` (true once every price the limits allow is published, so the answer can't move). When nothing fits, `found` is false and `reason` says why: `too_short` (the limits leave too little time) or `no_prices` (prices that far ahead aren't out yet).

```yaml
script:
  dishwasher_cheapest_overnight:
    alias: Dishwasher in the cheapest 3.5 hours, done by 07:00
    sequence:
      - action: watt_window.find_window
        data:
          duration: "03:30:00"
          finish_by: "07:00"
        response_variable: w
      - condition: template
        value_template: "{{ w.found }}"
      # Home Connect's delayed start, in seconds:
      - action: home_connect.start_selected_program
        data:
          device_id: YOUR_DISHWASHER_DEVICE_ID
          b_s_h_common_option_start_in_relative: "{{ w.starts_in_seconds }}"
      - action: notify.notify
        data:
          message: >-
            Dishwasher starts {{ as_timestamp(w.start) | timestamp_custom('%H:%M') }},
            done by {{ as_timestamp(w.end) | timestamp_custom('%H:%M') }}
            (saves about {{ (w.saving * 100) | round(0) }} c).
```

Appliances often take their delay in steps (say 30 minutes): round `starts_in_seconds` to a step between `start` and `latest_same_price_start` and it still costs the same.

## Spare solar now

Watt Windows plan ahead from forecasts. **Spare solar now** watches what's actually happening, and tells you when there's solar to spare right now:

- `sensor.watt_window_spare_solar_now_estimate`: spare solar in watts.
- `binary_sensor.watt_window_spare_solar_for_your_appliance`: on when the spare covers your appliance's watts (Settings, Cost estimates).

How it knows depends on your system:

- **If spare power goes to the grid**, the spare is simply what's going out: measured.
- **If your inverter holds the panels back instead** ("zero export"), the spare never shows up in any reading, because the panels only ever make what the house uses. What does show is the grid sitting at about zero while the panels produce: they're being held back. How much more they could make is an **estimate**: the solar forecast for right now minus what they're actually making. The sensor's `basis` and `is_estimate` attributes always say which it is, and the page marks it "estimate".

Readings are averaged over 5 minutes; the on/off sensor waits 3 minutes before switching on and 5 before switching off, so a passing cloud doesn't flick it. All adjustable on the Settings tab.

It uses the **live power sensors from your Energy dashboard** (Settings, Dashboards, Energy: the grid and solar "power" sensors), so usually there's nothing to set up. You can pick other sensors on the Settings tab instead; if your grid meter shows importing as a negative number, tick the box that says so.

## Heat pump advice

Your house and hot-water tank can work like a battery: store heat when power is cheap or solar is spare, and let the house coast through the dear hours. Switch on **Give heat pump advice** on the Settings tab and Watt Window adds `sensor.watt_window_heat_pump_advice`:

- **hold_back** when a stretch at least your margin cheaper (default 2 c/kWh) comes within the hours stored heat stays useful (default 4);
- **boost** when there's spare solar right now, or now is at least that much cheaper than the hours ahead;
- **normal** otherwise.

It stays in a mode for at least 60 minutes by default, so the compressor isn't cycled. Watt Window never touches the heat pump: your automation decides what each state means. The `since` attribute says when the current advice started; it carries over a restart when the advice is the same after it, so an automation can time how long a boost or hold back has run.

### Plan the day

The default advice looks only as far ahead as stored heat stays useful. Switch the planner to **Plan the day** and Watt Window plans boost, normal and hold back over every price it knows (up to about a day and a half), from:

- the outdoor temperature forecast of a weather entity;
- how much electricity your heat pump uses per degree-day, and the outdoor temperature where heating stops. **Suggest from history** works both out from your heat pump's heating energy sensor and an outdoor sensor;
- your house as a heat store: it can coast for the hours you set (at 0 °C outside, shorter when colder), and a boost banks a share of that. Rooms already at their setpoint take no extra heat, so that share is usually well under half;
- what a boost costs in efficiency (5 % by default; a higher flow temperature costs about 3 % per degree on many heat pumps).

Boosts and hold backs come in blocks of at least 2 hours, a boost lasts at most 4 hours, and the plan is redone every quarter-hour. The states are the same, so an automation written for the default advice keeps working. The sensor's `plan` attribute lists the coming blocks. With a ground-loop brine sensor, it also skips boosts while the brine is cold. How it works: [docs/heat-pump-plan.md](docs/heat-pump-plan.md).

```yaml
automation:
  - alias: Heat pump follows Watt Window
    triggers:
      - trigger: state
        entity_id: sensor.watt_window_heat_pump_advice
    actions:
      - action: climate.set_temperature
        target:
          entity_id: climate.heat_pump
        data:
          temperature: >
            {{ {'boost': 22, 'normal': 21, 'hold_back': 20}[trigger.to_state.state] | default(21) }}
```

## Home battery

Setup asks whether you have a home battery (you can skip it), and there's a matching switch in Configure and on the Settings tab. It's saved but doesn't change anything yet. With a battery, spare solar can be stored for later instead of used straight away, which changes which window is cheapest. That logic comes in a later version. Leave it off for now.

## Limits

- Needs Home Assistant 2026.9 or later and the Nord Pool integration.
- Windows are searched within the prices that are known. Before tomorrow's prices are published, the search only reaches the end of today.
- Solar is a forecast. On a cloudy surprise, the window will already have been chosen.

## More integrations

Part of a small family of Home Assistant integrations, built the same way and made to work together: see them all at [olivergill.com/home-assistant](https://olivergill.com/home-assistant/).

## Licence

MIT
