> ℹ If the problem you have is not listed here, it might be something that is fixed in an early access or alpha version, or it might be listed in [Known Issues](wiki/Known-Issues).

### Animation or sound is freezing repeatedly

You are probably using another plugin that animates morphs in a way that is incompatible with TittyMagic's Auto-Update Mass feature (see [Plugin Compatibility](wiki/Plugin-Compatibility)). To work around this, uncheck the Auto-Update Mass checkbox in the plugin UI.

### Breasts have no collision

Breast collision is temporarily disabled when the plugin calibrates. If the calibration fails due to some error, collision stays disabled, and the Freeze Motion/Sound checkbox also stays checked. To resolve this, toggle the person atom's collision off and on again in Control & Physics 1, uncheck the Freeze Motion/Sound checkbox and reload the plugin.

> ❗ This should not be an issue in TittyMagic 5.2 and later. If it still occurs, please report it - it indicates there's some bug that can be fixed.

### Breasts move too slowly

A common reason for this is low frame rate. Movement can appear slow whenever frame rate is lower than physics rate. See [Frame Rate, Physics Rate and Performance](wiki/Frame-Rate,-Physics-Rate-and-Performance). This wiki does not cover the topic of improving frame rate in Virt-A-Mate - check [Virt-A-Mate Hub](https://hub.virtamate.com/resources/categories/guides.13/) for guides on that topic.

If breasts move slowly even with synced physics rate and frame rate, check that the softness slider value is not too low, and reset any offsets on Spring, Fat Spring and Fat Mass in the Physics Params tab.

### Soft physics is not working

For breast soft physics to work, soft physics must be enabled in [User Preferences](https://hub.virtamate.com/wiki/user_preferences_performance/), on the Person atom itself in Control & Physics 1, and for breasts specifically in the plugin's Physics Params tab (or in F Breast Physics 1 before loading the plugin).

Soft physics is also not supported on a futa (male) character.

### Very large breasts bounce too easily

It's possible that hard collider sizes are out of proportion and incorrectly positioned. Hard colliders don't currently scale very well beyond breasts whose automatically estimated mass is 3.000 kg, and breasts that are particularly droopy or non-round in their base shape can also be problematic.

Manually configuring collider sizes and positions in the [Configure Hard Colliders](Breast-Hard-Colliders) window can help here.

***

[< Plugin Presets](Plugin-Presets) | [Known Issues >](Known-Issues)
