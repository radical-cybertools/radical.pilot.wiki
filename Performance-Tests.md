Architecture and implementation needs to be performance test driven so that the final product satisfies performance requirements. Performance is measured in terms of scalability along two axes: number of tasks and number of agents. 

We define three test categories:

1. Large number of cores owned by one agent, represented by one task queue (single HPC scenarios)  
2. Large number of cores owned by small number of agents (multiple HPC scenarios)
  * through one aggregate task queue (saga-pilot only scenario)
  * through one task queue per agent (saga-pilot + TROY)
3. Small number of cores owned by large number of agents (OSG / Cloud scenarios)
  * through one aggregate task queue (saga-pilot only scenario)
  * through one task queue per agent (saga-pilot + TROY)

Tests shall be defined as soon as the user-facing REST API has been defined and periodically run during all stages of the implementation period to ensure performance QoS and get an early handle on overall scalability and performance numbers and limits. 

### Scenario 1

Scale up the number of cores owned by a single agent:

* The largest HPC cluster we have access to is [STAMPEDE](http://www.tacc.utexas.edu/user-services/user-guides/stampede-user-guide): 
   * _normal_ queue: 256 nodes / **4K cores** 
   * _large_ queue: 1024 nodes / **10k cores** (by request)

Performance metrics are:

* **Overhead**: time the agent spends doing things other than job execution

### Scenario 2

### Scenario 3