Amongst the original RP requirements is this one:

* R-9:  perf: 10k concurrent CUs with 16 cores each, over 10 resources, in a single application (RepEx)

At the moment, we see a number of challenges to reach the advertised goals:

* the number of CUs per pilot agent is limited by the max number of processes per host.  We require about 2 processes per CU.
* the startup time of CUs is approx. 1/sec; startup time grows exponentially (python `popen()`) -- overall startup time for 1.000 concurrent CUs is in order of hours.
* while the RP API supports bulk operations in all relevant places, those bulks are sometimes unrolled and do not result in bulk operations on the database layer.  This causes a communication bottleneck for high-latency connections to the DB.
* The backfilling scheduler waits for pilot to confirm free cores before dispatching a new CU to that pilot.  This implies several DB roundtrips and process synchronization before the CU can be executed.  This delay is increased if the unit requires data to be staged in.  The BF scheduler should probably pre-assign (and stage) a number of units *before* the pilot actually confirms the resource availability.

