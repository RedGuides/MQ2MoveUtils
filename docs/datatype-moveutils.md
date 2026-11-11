---
tags:
  - datatype
---
# `MoveUtils`

<!--dt-desc-start-->
Members of this datatype relate to plugin settings and generic information and can be accessed via the ${MoveUtils} TLO.
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | bool Aggro
Displays true if you are facing your target and your target is facing you.
///

/// member | string Command
Displays the currently active command. MAKECAMP returns if a camp is setup but no other command is currently in use.
///

/// member | float DistStuck
Displays the amount of distance needed to have moved (compared against pulse average) or else considered stuck by stucklogic.
///

/// member | bool FullVerbosity
Displays true if fullverbosity is enabled.
///

/// member | bool GM
Displays true if BreakonGM fired.
///

/// member | bool MovePause
Displays true if mpause (PauseKB) is enabled.
///

/// member | int PauseMaxDelay
Displays the max delay for mousepause and mpause to resume command in ms.
///

/// member | int PauseMinDelay
Displays the min delay for mousepause and mpause to resume command in ms.
///

/// member | int PulseCheck
Displays the number of pulses used to average movement rate for stucklogic.
///

/// member | int PulseUnstuck
Displays the number of pulses successfully moved forward after being stuck to be considered unstuck.
///

/// member | bool Stuck
Displays true if plugin stucklogic has determined you are currently stuck.
///

/// member | bool StuckLogic
Displays true if stucklogic is enabled.
///

/// member | bool Summoned
Displays true if BreakonSummon is enabled and has fired due to your character being summoned beyond breakonsummon distance.
///

/// member | bool TotalSilence
Displays true if totalsilence is enabled.
///

/// member | bool TryToJump
Displays true if stucklogic trytojump is enabled.
///

/// member | bool Verbosity
Displays true if verbosity is enabled.
///

/// member | float Version
Displays the version number of the plugin.
///

/// member | string To string
Same as Command
///

<!--dt-members-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[float]: ../macroquest/reference/data-types/datatype-float.md
[int]: ../macroquest/reference/data-types/datatype-int.md
[string]: ../macroquest/reference/data-types/datatype-string.md
<!--dt-linkrefs-end-->
