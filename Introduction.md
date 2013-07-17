## Requirements

### Mission Statement

The goal of saga-pilot is to develop a new Pilot-Job implementation that can be used:

1. by the RADICAL group to design and execute distributed computing experiments
2. by production users to run large-scale workload across national and international cyberinfrastructure 

### Functional Requirements 

* 

### Non-Functional Requirements 

* Compatibility with Pilot-API
* Implement P* semantics

### Scalability Requirements 

* Scale Up: Use maximum number of cores available on largest XSEDE machine (stampede - 10k - by request) concurrently (i.e., 10k tasks) without significant overhead.
* Scale Out: 10k concurrent tasks on ~ 1000 _small_ agents (target use case OSG & Cloud: 4-12 cores / agent) without significant overhead.
* Scale Across: 20k concurrent tasks in a hybrid up/out configuration.

### Constraints

* No direct support for workflows, i.e., dependencies between tasks
* No support for mulit-user pilots (agents)
* No security delegation 

***

## Architecture


### Modular Component Architecture

### Remote REST API + API Clients