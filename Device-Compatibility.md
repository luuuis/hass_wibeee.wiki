## User-reported device compatibility

The following devices have been reported to work with the Home Assistant: Wibeee (and Mirubee) energy monitor custom component.

| Device               | Firmware | Support | Notes                                                                      |
|----------------------|----------|---------|----------------------------------------------------------------------------
| Wibeee Box Mono      | 3.4.634  | ✅      | Working fine with 2s polling interval.                                     |
|  ↳                   | 4.4.124  | ✅      | Using polling interval lower than 15s may make the device become unstable. |
|  ↳                   | 4.4.157  | ✅      | Device can report incorrect (absurd) energy values, see [#35](https://github.com/luuuis/hass_wibeee/issues/35). |
|  ↳                   | 4.4.171  | ✅      | >= v3.4.0 |
| Wibeee Box TRI       | 4.4.124  | ✅      | Using polling interval lower than 15s may make the device become unstable. |
|  ↳                   | 4.4.163  | ✅      | Stable with 60s polling interval and push support for real-time updates.   |
|  ↳                   | 4.4.167  | ✅      | |
|  ↳                   | 4.4.171  | ✅      | >= v3.4.0 |
| Wibeee One           | 3.3.130  | ❌      | Device not pushing data to Server URL, see [#175](https://github.com/luuuis/hass_wibeee/issues/175). |