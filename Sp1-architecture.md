This is a high-level overview over the [SINON.sp1](Sp1) architecture ([PDF Version](https://github.com/saga-project/saga-pilot/wiki/pics/saga-pilot-arch.pdf))

[[pics/saga-pilot-arch.png]] 

The Sinon client modules are basically a thin layer which translate API activities into state changes, which are recorded in a remote [Redis](http://www.redis.io/) database.  The pilot agents are pulling state from the same database -- so there is no direct communication between Sinon and the pilot agents, but all communication is routed via Redis.

The picture also includes an (unsorted) set of interactions, which exemplarily show the relation of API calls to Redis state changes.  Not show is the pilot agent startup sequence -- which is a SAGA job submission, where the pilot agent process receives the Redis URL, session ID and pilot ID as command line or environment settings.

[[pics/architecture.sp1.png]] 

### Legend:

  * ` 1` : `UnitManager.__init__ ('scheduler')`
  * ` 2` : `UnitManager.submit_unit (unit_description)` (no pilots yet.  If
              there would be exactly one pilot, this would equal to direct 
              submission)
  * ` 3` : `Unit.get_state ()`
  * ` 4` : `UnitManager.add_pilot (pilot)`
  * ` 5` : `PilotManager.__init__ ()`
  * ` 6` : `PilotManager.submit_pilot (pilot_description)`
  * ` 7` : `Pilot.get_state ()`

  * ` 8` : `Unit` is registered (not scheduled, as there is no `Pilot`)
  * ` 9` : `Unit` submission triggers scheduler if there are (more than one) pilots
  * `10` : `UnitManager` registers itself upon creation (Pilot manager does, too
             left out here)
  * `11` : Scheduler can move units around == asignment.  Scheduler is
             triggered by API calls (`UnitManager.submit_unit()`), but runs in
             a thread and can continously re-scheduler.
  * `12` : `Pilot` registers itself upon submission
  * `13` : Pilot agent is assigned to a registered `Pilot` entry upon startup
  * `14` : Pilot agent pulls for newly assigned `Unit`s (or gets notified via
             Redis pubsub)