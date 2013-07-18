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
  * single user / single application: modules bound to application
  * user community, multiple applications: services with user / application sessions
* **cleanly** extensible toward 
  * different backends  (pluggable agents)
  * different workloads (pluggable schedulers)
* compatibility with Pilot-API


### Excluded Requirements:

* multi-user pilots (useless if you cannot to accounting and sandboxing, but that would require system layer functionality)
* credential delegation (this seems just too hard for us to attempt at the moment.  However, we will need other means to solve the data transfer problems)
* pilot placement intelligence (saga-pilot schedulers are limited to CU placement decisions)

### Scalability Requirements 

* **Scale Up:** per pilot, use maximum number of cores available on largest XSEDE machine (stampede - 10k - by request) concurrently (i.e., 10k tasks), without significant overhead.
* **Scale Out:** 10k concurrent tasks on ~ 1000 _small_ pilots (target use case OSG & Cloud: 4-12 cores / agent), without significant overhead.
* **Scale Across:** 20k concurrent tasks in a hybrid up/out configuration.
* **Framework Scalability:** multiuser mode: 10 different backends, 10 concurrent users, with 10 concurrent applications each.


### Constraints

* No direct support for workflows (some schedulers might interpret task dependencies though)
* No support for multiuser pilots (agents)
* No security delegation (don't attempt to implement X509 delegation)

***


## Architecture

![arch](https://raw.github.com/saga-project/saga-pilot/master/doc/architecture.png?login=andre-merzky&token=83bcd58097e19345fbcf54c8ca2adf3d)

* modular component architecture: 
  * separate pilot manager and queue manager into separate modules/services
  * separate notification/callback system for state updates etc.
    (supports flexible information flow to/from pilots, service, applications)
* Queue as central concept for CU management (*)

(*) 'Queue' in the sense as queuing systems use the term, not in the programming abstraction sense

### Remote REST API + API Clients

