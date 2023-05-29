# Change Log
## 3.0.2 -- May 29, 2023

## Removed Action -- ClearZone
Replaced by ClearFXSlot

## New Action -- ClearFXSlot
ClearFXSlot deactivates the current FX Slot Zone and zeros all Widgets.
Very handy if you have an 8 channel surface like an MCU, X Touch, MCU Extender etc., that you use to map FX using FXMenu.


## 3.0.1 -- May 26, 2023

### Fix for slamming faders
Faders no longer zero when switching Zones.
This means there should be no more Fader "slamming".

### New Action -- ClearZone
ClearZone deactivates the current Zone and zeros all Widgets in the current Zone.
Very handy if you have an 8 channel surface like an MCU, X Touch etc., that you use to map FX using FXMenu.

Typical usage:

Zone "VST: UAD Harrison 32C (Universal Audio, Inc.)" "Har32C"

    	Plugin      		ClearZone

When you press Plugin you will be returned to the FXMenu.



