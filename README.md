# Frigate False Alarm Prevention

Home Assistant blueprint that turns selected [Frigate](https://frigate.video) zones off over MQTT while a presence entity is on, so expected people do not create alerts, and turns them back on afterwards. Which presence source you use, for example Bluetooth, Wi-Fi or a door sensor, is up to you.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fcoruscant187%2Fha-frigate-false-alarm-prevention%2Fblob%2Fmain%2FFrigate_False_Alarm_Prevention%2Ffrigate_false_alarm_prevention.yaml)

## Requirements

- Home Assistant 2024.10 or later with the MQTT integration, connected to the same broker as Frigate.
- A Frigate version that supports the topic `<prefix>/<camera>/zone/<zone>/set`.
- Frigate alerts that depend on the zones you want to suppress (`review.alerts.required_zones`).
- One or more presence entities (`binary_sensor` or `input_boolean`) that are `on` while the expected person is present. Add any delay or hysteresis to the entity itself.

## Setup

1. Import the blueprint with the button above.
2. Create an automation from the blueprint and select the presence entities.
3. Enter each zone as `camera/zone`, using the IDs from the Frigate configuration, for example `front_door/entrance`.
4. Optionally add suppression conditions, for example an `input_boolean` to switch the feature on and off.
5. Test: while present, the zones should show as off in Frigate; after leaving, they should be on again.

The camera ID is the key under `cameras:` in the Frigate configuration, not its friendly name. Each zone is listed under its camera:

```yaml
cameras:
  front_door:      # camera ID
    zones:
      entrance:    # zone ID → front_door/entrance
        coordinates: ...
```

## Behavior

While at least one presence entity is `on` and all suppression conditions pass, the listed zones are turned off. Otherwise they are turned on. Unknown or unavailable entities count as off, so alerts stay enabled when presence data is missing.

The desired state is sent on every presence change, when Home Assistant starts, when Frigate comes online and once a minute. This restores the zones after a Frigate restart and catches missed messages.

If a zone entry or the MQTT prefix is invalid, a notification names the affected entries and no zones are changed until the configuration is fixed. The notification disappears automatically after the next valid run.

## Limitations

- A zone that is turned off is off for everything in Frigate that uses it, not only for alerts.
- Existing alerts are not deleted or changed.
- Disabling or deleting the automation leaves the zones in their last state. Make sure they are on before you do so.
- Suppression is only as reliable as the presence entity. Anyone who triggers it suppresses alerts.

## License

[MIT](LICENSE)
