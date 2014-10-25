Amongst the original RP requirements is this one:

* R-9:  perf: 10k concurrent CUs with 16 cores each, over 10 resources, in a single application (RepEx)

Another interesting target for RP performance would be to compare it to [Cram][cram](https://docs.google.com/file/d/0BxhScNTfghRIS2NRWk1nbnlxWGZ6ZEZYRmNNUzFhZEx5aV9J/edit)

* 1,572,864 jobs on 96k nodes (Sequoia)
* process spawning etc: 104.5 s 
* tmp file (2 files/proc) creation on lustre: 1167.7 s 
* memory footprint: <10MB

At the moment, we see a number of challenges to reach the advertised goals:

* the number of CUs per pilot agent is limited by the max number of processes per host.  We require about 2 processes per CU.
* the startup time of CUs is approx. 1/sec; startup time grows exponentially (python `popen()`) -- overall startup time for 1.000 concurrent CUs is in order of hours.
* while the RP API supports bulk operations in all relevant places, those bulks are sometimes unrolled and do not result in bulk operations on the database layer.  This causes a communication bottleneck for high-latency connections to the DB.
* The backfilling scheduler waits for pilot to confirm free cores before dispatching a new CU to that pilot.  This implies several DB roundtrips and process synchronization before the CU can be executed.  This delay is increased if the unit requires data to be staged in.  The BF scheduler should probably pre-assign (and stage) a number of units *before* the pilot actually confirms the resource availability.
* The agent process(es) uses some resources on core 0, and for large scale pilots, that may a become significant portion, slowing down the CUs assigned to core 0.  We should probably use dedicated resources for the agent process(es) at larger scale.