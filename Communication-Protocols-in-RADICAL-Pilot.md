# Communication Types

There are 3 different communication types present in RP:

1. moving stateful entities through a network of state-enacting components (see [[State Management in RADICAL-Pilot]])
  * this communication type strongly influences overall RP performance
  * the mechanism may differ, depending if communicating components are co-threads (1.a), co-processes (1.b), or remote processes (1.c)
2. sending state change notifications to persistent storage (currently MongoDB), and to consumers (async callbacks)
  * this can influence performance in some cases, when timely reactions on those events are needed (late binding scheduler)
  * persistent storage of events (2.1) and communication of events (2.2) can in principle be decoupled.   
  * the latter again differs in implementation, depending on co-locality of producer and consumer, and depending if the consumer is known or not (1.a-d)
3. sending log and profile information to persistent storage (currently file system)
  * this is not performance critical, as long as it does not significantly slow down operation otherwise, and as long as the data reach persistent storage eventually.  
  * this is also optional, ie. can be turned on and off per application instance.


# Old Implementation

 * 1.a: 