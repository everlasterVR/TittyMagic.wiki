As a rule, any other plugin adjusting breast physics settings, breast morphs or breast hard colliders is not compatible with TittyMagic. Depending on what those plugins do, things might still work without errors, and in some cases you might find there to be some kind of synergy between TittyMagic and another plugin. But in general, TittyMagic is designed to work best without other breast adjustment plugins.

### Plugins which adjust non-pose morphs

Plugins which adjust morphs continuously/dynamically can cause issues with TittyMagic, even if the morphs are not specifically breast morphs. As long as the morphs being adjusted are not marked Pose morphs and affect skin vertices in the chest area (even a little bit), TittyMagic will detect changes to those morphs as indications that breast size has changed. When the Auto-Update Mass checkbox is checked (which it is by default), this triggers a calibration which freezes animation for a short duration.

Plugins that are known to have this issue include at least:

- E-Motion 4.0
- VAMMoan

These plugins are still usable with TittyMagic if Auto-Update Mass is unchecked. But to prevent the issue in the first place, morphs adjusted dynamically while TittyMagic is active should be marked as Pose morphs: set `isPoseControl: true` in the morph .vmi file.

The issue in general concerns any non-pose morph adjustments, e.g. ones done with transition triggers in the scene, or ones done manually in the Female Morphs tab.

### Plugins which animate bone morphs

Adjustment of morphs which have bone morphs can cause TittyMagic's breast morph animations to vibrate wildly when the physics rate and frame rate are out of sync. Bone morphs should not be animated. In the case of plugins which animate bone morphs, it's recommended that those are replaced.

### Plugins which adjust breast physics

TittyMagic applies physics directly onto the person atom, bypassing the functionality in Virt-A-Mate's F Breast Physics 1 and F Breast Physics 2 tabs. For that reason, the content in those tabs is hidden - but the original physics settings are still exposed to triggers. Adjusting those original physics settings is not recommended while TittyMagic is active.

In addition, some parameters are updated by TittyMagic continuously, and any changes made by other sources to the original physics setting are ineffective. For example, Supa Additional Cloth Physics is not fully compatible for this reason.

***

[< Known Issues](Known-Issues)
