# Radar

Radar detects a limited subset of entities withing a max detection range. It will then trigger nearby missiles and a redstone alarm signal for threats in a trigger area. See [ICBM Wiki](https://github.com/BuiltBrokenModding/ICBM-Classic/wiki/Radar) for specifics on how the radar works. Remain parts of this page will only cover functions exposed for CC to use.

## Function - detection_range

`getDetectionRange(): int` - provides max detection range in meters of the radar

`setDetectionRange(meters: int): void` - sets the max detection range in meters

## Function - trigger_range

`getTriggerRange(): int` - provides alarm trigger range in meters of the radar

`setTriggerRange(meters: int): void` - sets the alarm trigger range in meters

## Function - getContacts(bool, int)

Method to provide access to the radar's detected entity data set.