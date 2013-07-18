## Requirements

### Mission Statement

The goal of saga-pilot is to develop a new Pilot-Framework implementation that can be used:

1. by the RADICAL group to design and execute distributed computing experiments
2. by production users to run large-scale workload across national and international cyber-infrastructures


### Functional Requirements 

* provide the known pilot job semantics (P*, BigJob)
* suitable as underpinning pilot layer for AIMES (and thus TROY)
* suitable as pilot framework for production infrastructures, while operating fully in user space


### Non-Functional Requirements 

* code simple (as simple as possible, but no simpler)
* easy to maintain 
* support different deployment modes
* **cleanly** extensible toward 
  * different backends  (pluggable agents)
  * different workloads (pluggable schedulers)
* compatibility with Pilot-API


### Scalability Requirements 

* **Scale Up:** per pilot, use maximum number of cores available on largest XSEDE machine (stampede - 10k - by request) concurrently (i.e., 10k tasks), without significant overhead.
* **Scale Out:** 10k concurrent tasks on ~ 1000 _small_ pilots (target use case OSG & Cloud: 4-12 cores / agent), without significant overhead.
* **Scale Across:** 20k concurrent tasks in a hybrid up/out configuration.


### Constraints

* No direct support for workflows (some schedulers might interpret task dependencies though)
* No support for mulit-user pilots (agents)
* No security delegation (don't attempt to implement X509 delegation)

***


## Architecture

### Modular Component Architecture

### Remote REST API + API Clients