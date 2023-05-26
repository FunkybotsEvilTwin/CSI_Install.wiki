# Change Log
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

When you press the Plugin you will be returned to the FXMenu.



