---
tags:
  - datatype
---
# `moveto`

<!--dt-desc-start-->
Members of this datatype relate to the '/moveto' command and can be accessed via the ${MoveTo} TLO.
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | float ArrivalDist
Acceptable arrival distance.
///

/// member | float ArrivalDistX
Acceptable arrival distance for precisex.
///

/// member | float ArrivalDistY
Acceptable arrival distance for precisey.
///

/// member | bool Broken
Returns true if BreakonAggro or BreakonHit event have halted moveto prematurely.
///

/// member | bool CampStopped
Displays true if within moveto distance of makecamp Y X location.
///

/// member | bool Moving
Displays true if moveto or camp return is active.
///

/// member | bool Stopped
Displays true if the last moveto command completed successfully.
///

/// member | bool UseWalk
Returns true if UseWalk is enabled.
///

/// member | bool To string
Displays on if a moveto command is active.
///

<!--dt-members-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[float]: ../macroquest/reference/data-types/datatype-float.md
<!--dt-linkrefs-end-->
