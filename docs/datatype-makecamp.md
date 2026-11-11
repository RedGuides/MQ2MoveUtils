---
tags:
  - datatype
---
# `makecamp`

<!--dt-desc-start-->
Members of this datatype relate to the '/makecamp' command and can be accessed via the ${MakeCamp} TLO.
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | string Status
Displays status of MakeCamp command. AltCamp returns off.
///

/// member | bool Leash
Displays true if leash is enabled.
///

/// member | float AltAnchorX
Location of current altcamp X anchor.
///

/// member | float AltAnchorY
Location of current altcamp Y anchor.
///

/// member | float AltCampDist
Distance to altcamp anchor from your current location. Returns 0.00 if altcamp not established.
///

/// member | float AltRadius
Size of altcamp radius.
///

/// member | float AnchorX
Location of current camp X anchor.
///

/// member | float AnchorY
Location of current camp Y anchor.
///

/// member | float Bearing
Bearing (heading) of camp scattering.
///

/// member | float CampDist
Distance to camp anchor from your current location. Returns 0.00 if camp is disabled.
///

/// member | float CampRadius
Size of camp radius.
///

/// member | float LeashLength
Size of Leash Length. (Greater than or equal to CampRadius)
///

/// member | int MaxDelay
Displays the max delay for auto-returning to camp in ms. (125 or more greater than MinDelay)
///

/// member | int MinDelay
Displays the min delay for auto-returning to camp in ms. (125 or greater)
///

/// member | bool ReturnHaveTarget
Displays true if ReturnHaveTarget is enabled.
///

/// member | bool Returning
Displays true if /makecamp return issued.
///

/// member | bool ReturnNoAggro
Displays true if ReturnNoAggro is enabled.
///

/// member | bool ReturnNotLooting
Displays true if ReturnNotLooting is enabled.
///

/// member | float ScatDist
Distance from anchor to perform scatter.
///

/// member | float ScatSize
Size of scattering radius.
///

/// member | bool Scatter
Displays true if camp scattering enabled.
///

/// member | string To string
Same as Status.
///

<!--dt-members-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[float]: ../macroquest/reference/data-types/datatype-float.md
[int]: ../macroquest/reference/data-types/datatype-int.md
[string]: ../macroquest/reference/data-types/datatype-string.md
<!--dt-linkrefs-end-->
