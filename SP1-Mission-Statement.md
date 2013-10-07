
### [[Sinon.SP1]](SP1) Mission Statement

The first implementation of SAGA-Pilot (aka. Sinon) will focus **solely** on the research purposes of the RADICAL group, and aims to specifically support:

 * the implementation and evaluation of scheduling algorithms,
 * the investigation and refinement of P* semantics,
 * the investigation of data management capabilities in the P* layer, 
 * the implementation of [Troy](https://github.com/saga-project/troy/wiki/) as higher level workload orchestration layer,
 * the verification of F* modeling efforts, as a platform for verifiable, reproducible and consistent experiments.

 
Sinon is **not** aiming to

 * be a high-performance or high-scalability framework,
 * operate securely on multiple DCIs,
 * operate concurrently across multiple DCIs, 
 * is user friendly (on the level of domain scientists),
 * handle NAT and Firewall connectivity issues transparently,
 * provide simple means for debugging, auditing, provenance.

That is not to say that those properties 'must not be implemented', but rather that they are not  first-order concerns in the design and architecture of Sinon.

 


