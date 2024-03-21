| Machine | Version | Function | Inputs | Output | Usage |
| ------- | ------- | -------- | ------ | ------ | ----- |
| all supported | 1.0.2 | getEnergyData | - | [energy_stored: Int, energy_limit: Int] | Way to get energy information about a machine in FE |
| all supported | 1.0.2 |  getEnergy | - | energy_stored | Energy stored in FE |
| all supported | 1.0.2 |  getEnergyLimit | - | energy_limit: Int | Energy limit in FE |
| all supported | 1.1.0 |  getMachineInfo | - | Table<Key,Value> | Various information about the machine. Useful for seeing server specific settings to adjust algs. |
| | | | | | |
| radar | | getDetectionRange | - | detection_range: Int | Gets the assigned max range to detect contacts |
| radar | | setDetectionRange | meters: Int | - | Allows setting the detection range |
| radar | | getTriggerRange | - | trigger_range: Int | Gets the alarm trigger range|
| radar | | setTriggerRange | meters: Int | - |  Allows setting the trigger range |
| radar | | getContacts | trigger_area: Boolean, count_limit: Int | Table<index: Int, entity: EntityData>, table_size: Int, detected | Gets a list of active detected contacts. First argument allows switching between entire list or those in alarm trigger area. Second argument is optional and will return limited number with default being 10. |
| | | | | | |