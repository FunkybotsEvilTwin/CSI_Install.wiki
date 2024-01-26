# Change Log
## 3.2.3

### Added Asparion D700 support

## 3.2.2

### Fixed GoFXSlot bug

CSI no longer presents dialog if FX slot is empty.

## 3.2.1

### Faderport Classic Support

Added support for the original Faderport.

### Implemented ToggleRestrictTextLength for OSC

You can now use ToggleRestrictTextLength for OSC devices.

## 3.2.0

### Improvements to Automap and Remap Including a Learn Function

Major improvements to Remap including the ability to see all Widgets for a particular cell, as well as much improved internals for Automap and Remap.

See the Wiki for details - https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Mapping:-Automapping,-Learn-Mode,-and-Remap-Window

### Added Advanced Options for Grouping surfaces

You can now Group Surfaces with regard to Sends, Receives, FXMNenu, Modifiers, etc.

Details to follow soon on the Wiki.

For instance you can set an MCU and Extender to share modifier state without affecting, say, an OSC device.

### Added new "Custom" Associated Zone

You can use this Zone for whatever you would like. It has a Selected Track Navigator.

## 3.1.0

### RemapAutoZone Dialog Now Implements Proper Drag n Drop

In addition, you can open the edit dialog with either the Edit button or by double clicking on an item.
In the edit dialog, you can now specify step sizes and you can choose whether you want a Rotary or Rotary Push.
We will add more features to the edit dialog in the future.

## 3.0.8

### Added Support Files

Support files for the soon to be added SCE24

## 3.0.7

### Improved RemapAutoZone Dialog

Hopefully made things a bit more clear

## 3.0.6

### New Action -- RemapAutoZone

First, map a widget to this Action : e.g. F4 RemapAutoZone

You can now reorder auto generated Zone lines.

You can edit the display text.

You can edit the FX name alias.

You need to activate an auto generated Zone with either a Focused FX Zone or an FXSlot Zone via FXMenu.

Then trigger RemapAutoZone -- e.g. press F4

A dialog will appear.

You can directly edit the FX alias.

The auto generated Zone lines appear in a list box.

Select an item.

Press the Edit button to edit the display text.

To reorder the item you can press the U and D buttons.

You can also drag outside the list box to reorder -- you cannot drag inside the list box due to some list box limitations.

If you are on a Mac, you can also use the keyboard left/right arrow keys.

Press Save to apply the changes.

## 3.0.5 -- June 7, 2023

### Redesigned X Touch Colour Handling

The default is white, as per the X Touch native default.

This should eliminate those little low Track count gotchas.

When a fixed colour or colours are set for the Track Zone, Restore now works properly.

## 3.0.4 -- June 3, 2023

### Fix for Issue #1
Adding a hardware output on a track in Reaper no longer breaks sends on that track.

## 3.0.3 -- June 1, 2023

### New Action -- ClearSelectedTrackFX
ClearSelectedTrackFX deactivates the Selected Track FX Zones and zeros all Widgets.

### New Action -- ClearFocusedFXParam
ClearFocusedFXParam deactivates the Focused FX Param Zone and zeros all Widgets.

### New Action -- ClearFocusedFX
ClearFocusedFX deactivates the Focused FX Zone and zeros all Widgets.
For a good discussion of usage, please see this post from MT4U https://forum.cockos.com/showpost.php?p=2681234&postcount=22727

## 3.0.2 -- May 29, 2023

### Removed Action -- ClearZone
Replaced by ClearFXSlot

### New Action -- ClearFXSlot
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



