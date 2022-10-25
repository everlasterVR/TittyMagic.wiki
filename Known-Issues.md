Any issue not listed here might be mentioned in [Troubleshooting](Troubleshooting).

| Status | Issue |
|--------|-------|
| Fix planned for v5.3 | Hard collider sizes and positions are not adjusted for **Atom Scale** and **World Scale**. It's best to use 1.000 (or close to) for both. |
| Fix planned for v5.3 | **World Scale** is not taken into account when calculating physics parameter values. When World Scale is not 1.000, you can try fix physics manually by adjusting offsets for Breast Mass, Fat Collider Radius and Fat Distance Limit. |
| Fix planned for v5.3 | Adjusting **Gravity** in the Scene Misc settings is not currently taken into account - the Breast Gravity effect assumes normal gravity. |
| ✔ Fixed in v5.2 | **Twist Angle Target** doesn't work correctly when the person is upside down. |
| TBD | Adjusting **Breast Spring/Damper Multiplier** in a clothing item's settings has no effect while TittyMagic is active. Proper support for clothing-dependent breast physics is planned for a future version. |
| TBD | Hard colliders are unoptimized for female characters with **soft physics disabled**. This could be improved, but for now if you want good collision physics, enable soft physics. |
| No fix | While the plugin hides VaM's original physics settings in the F Breast Physics tabs, it's still possible to make changes to those settings with triggers, by loading presets or programmatically with other plugins. This might cause some physics settings to be incorrect until the next time the plugin calibrates physics. You can trigger calibration manually with the Recalibrate physics button. |
| No fix | **Futa** character physics is limited. The male geometry which does not support soft physics in VaM. Due to this limitation, dynamic morph adjustments are also less sophisticated than with female geometry. |
| TBD | **Futa** characters lack hard colliders. VaM doesn't have breast hard colliders for male characters, but they could be added separately by the plugin in a future version. |

***

[< Troubleshooting](Troubleshooting) | [Plugin Compatibility >](Plugin-Compatibility)
