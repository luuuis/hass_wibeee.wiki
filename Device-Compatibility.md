## User-reported device compatibility

The following devices have been reported to work with the Home Assistant: Wibeee (and Mirubee) energy monitor custom component.

| Device               | Firmware | Support | Notes                                                                       | 
|----------------------|----------|---------|------------------------------------------------------------------------------
| Wibeee Box Mono      | 3.4.634  | ✅      | Using `scan_interval` 2sec working fine.                                    |
|  ↳                   | 4.4.124  | ✅      | Using `scan_interval` lower than 15 may make the device become unstable.    |
|  ↳                   | 4.4.157  | ✅      | Device can report incorrect (absurd) energy values, see [#35](https://github.com/luuuis/hass_wibeee/issues/35). |
| Wibeee Box TRI       | 4.4.124  | ✅      | Using `scan_interval` lower than 15 may make the device become unstable.    |
