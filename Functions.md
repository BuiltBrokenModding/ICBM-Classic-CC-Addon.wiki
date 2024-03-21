| Machine | Version | Function | Inputs | Output | Usage |
| ------- | ------- | -------- | ------ | ------ | ----- |
| all supported | 1.0.2 | getEnergyData | - | [energy_stored: Int, energy_limit: Int] | Way to get energy information about a machine in FE |
| all supported | 1.0.2 |  getEnergy | - | energy_stored | Energy stored in FE |
| all supported | 1.0.2 |  getEnergyLimit | - | energy_limit: Int | Energy limit in FE |
| all supported | 1.1.0 |  getMachineInfo | - | Table<Key,Value> | Various information about the machine. Useful for seeing server specific settings to adjust algs. |
| | | | | | |
| radar | | [getDetectionRange](https://github.com/BuiltBrokenModding/ICBM-Classic-CC-Addon/wiki/Radar#function---detection_range) | - | detection_range: Int | Gets the assigned max range to detect contacts |
| radar | | [setDetectionRange](https://github.com/BuiltBrokenModding/ICBM-Classic-CC-Addon/wiki/Radar#function---detection_range) | meters: Int | - | Allows setting the detection range |
| radar | | [getTriggerRange](https://github.com/BuiltBrokenModding/ICBM-Classic-CC-Addon/wiki/Radar#function---trigger_range) | - | trigger_range: Int | Gets the alarm trigger range|
| radar | | [setTriggerRange](https://github.com/BuiltBrokenModding/ICBM-Classic-CC-Addon/wiki/Radar#function---trigger_range) | meters: Int | - |  Allows setting the trigger range |
| radar | | [getContacts](https://github.com/BuiltBrokenModding/ICBM-Classic-CC-Addon/wiki/Radar#function---getcontactsbool-int) | trigger_area: Boolean, count_limit: Int | Table<index: Int, entity: EntityData>, table_size: Int, detected | Gets a list of active detected contacts. First argument allows switching between entire list or those in alarm trigger area. Second argument is optional and will return limited number with default being 10. |
| | | | | | |
| launcher & cruise | | getMissiles | | | |
| launcher & cruise | | launch | | | |
| launcher & cruise | | getInaccuracy | | | |
| launcher & cruise | | getStatus | | | |
| launcher & cruise | | preCheckLaunch | | | |
| | | | | | |
| cruise launcher | | getTarget | | | |
| cruise launcher | | setTarget | | | |
| cruise launcher | | isAimed | | | |
| cruise launcher | | getAimCurrent | | | |
| cruise launcher | | getAimTarget | | | |
| | | | | | |
| launcher | | getLockHeight | | | |
| launcher | | getLockHeight | | | |
| launcher | | getFiringDelay | | | |
| launcher | | setFiringDelay | | | |
| | | | | | |
| connector | | getLaunchers | | | |
| connector | | launch | | | |
| | | | | | |