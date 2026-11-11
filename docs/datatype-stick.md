---
tags:
  - datatype
---
# `stick`

<!--dt-desc-start-->
Members of this datatype relate to the '/stick' command and can be accessed via the ${Stick} TLO.
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | bool Active
Displays true if any form of stick is active.
///

/// member | bool Always
Returns true if /stick always is active.
///

/// member | bool Behind
Displays true if currently behind target (regardless of /stick behind), false if outside of stick dist or not behind.
///

/// member | bool Broken
Returns true if BreakonHit event has halted stick prematurely.
///

/// member | float Distance
Current distance used by stick.
///

/// member | float DistMod
Current stickdist modifier.
///

/// member | float DistModPercent
Current stickdist percent modifier.
///

/// member | bool Loose
Displays true if loose sticking is enabled.
///

/// member | bool MoveBack
Displays true if moveback is active.
///

/// member | bool MoveBehind
Displays true if stick behind is active.
///

/// member | bool Paused
Displays true if plugin is paused.
///

/// member | bool Pin
Displays true if stick pin is active.
///

/// member | string Status
Displays on if any form of stick is active.
///

/// member | int StickTarget
Returns spawnid of stick target if stick id/hold used, else spawnid of current target, 0 if no target and id/hold not used.
///

/// member | string StickTargetName
Returns DisplayedName of stick target if stick id/hold used, else current target or None if no target and hold/id not used.
///

/// member | bool Stopped
Displays true if stick is within stick distance.
///

/// member | string To string
Same as Status
///

<!--dt-members-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[float]: ../macroquest/reference/data-types/datatype-float.md
[int]: ../macroquest/reference/data-types/datatype-int.md
[string]: ../macroquest/reference/data-types/datatype-string.md
<!--dt-linkrefs-end-->
