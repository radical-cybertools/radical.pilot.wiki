### [Sinon.SP1](SP1) Mission Statement

The first implementation of SAGA-Pilot (aka. Sinon) will focus **solely** on the research purposes of the RADICAL group, and aims to specifically support:

* **The implementation and evaluation of scheduling algorithms.**
    * A plugin mechanism allows to exchange unit scheduler algorithms.
    * Scheduler algorithms can act upon pilots in `PENDING` and `ACTIVE` states, and upon units in `NEW` and `PENDING` states.
    * Scheduling decisions are enacted by Sinon.
* **The investigation and refinement of P* semantics.**
    * The differences between the BigJob pilot API and the Sinon Pilot API are motivated and documented.
    * The mapping of Sinon components to P* components is motivated and documented.
    * Sinon supports research on PilotData (see below).
* **The investigation of data management capabilities in the P* layer.**
    * The pilot data strand of Sinon is implemented symmetrically to the pilot job strand.
    * Data management pilots and data managing scheduler plugins can be implemented and integrated with moderate effort.
* **The implementation of [Troy](https://github.com/saga-project/troy/wiki/) as higher level workload orchestration layer.**
    * Sinon supports the use cases and traces as defined by troy, within the defined performance expectations.
    * Sinon is integrated with Troy, and can be used as backend. 
* **The verification of F* modeling efforts, as a platform for verifiable, reproducible and consistent experiments.**
    * Sinon can be used to run synthetic, well defined workloads, to complement modeling efforts in F* with experiments.
    * Sinon performance is easy to measure, and  well understood.

 
Sinon is **not** aiming to

 * be a high-performance or high-scalability framework,
 * operate securely on multiple DCIs,
 * operate concurrently across multiple DCIs, 
 * is user friendly (on the level of domain scientists),
 * handle NAT and Firewall connectivity issues transparently,
 * provide simple means for debugging, auditing, provenance.

That is not to say that those properties 'must not be implemented', but rather that they are not  first-order concerns in the design and architecture of Sinon.

 

