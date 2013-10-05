The  Sinon `UnitManager` classes are responsible for assigning and enacting submitted `Unit`s on the respectively available `Pilot`s.  The specific placement algorithm is encapsulated in scheduler plugins, to support research and experiments on different scheduling strategies.

The scheduler plugin interface is rather simple:

 * Scheduler components must be installed under `troy/plugins/scheduler/troy_unit_scheduler_[name].py`, where name should be a short and descriptive string like `round-robin`, etc.
 * the scheduler module must include two structures:
    * a description dictionary like this one:
```
    PLUGIN_DESCRIPTION = {
        'name'        : 'round_robin', 
        'version'     : '0.1',
        'type'        : 'unit_scheduler', 
        'description' : 'simple scheduler, assigns CUs to pilots in round-robin fashion.'
    }
```
    * the scheduler class, similar to this stub:
```
class PLUGIN_CLASS (object) :
    def __init__ (self, unit_manager, units) :
        ...
    def run (self) :
        ...
```
