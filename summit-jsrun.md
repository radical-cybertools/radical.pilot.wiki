---

## JSRUN Stress testing

  * purpose: determine error rate dependencies
  * parameters: pilot size, unit size, unit runtime, unit concurrency, spawn rate
  * [test matrix](https://docs.google.com/spreadsheets/d/1Mmw3Fw9Yt5hUo5FLenqeJRM5F3OBfyM4-hRH-aPxJ4g/)
  * test script
  * analysis

---

## JSRUN Issues

The following issues affect the execution of RCT on Summit. 

### Open

#### [CCS #399015] jsrun segfault and failure
  - contact: George Markomanolis
  - jsrun dumped core on a unit, all subsequent jsruns fail, even in new pilot instances, as they fail to contact the PMIx layer.
  - reproducer provided
  - DONE: test reproducibility with multiple users - issue was confirmed, reproducer is viable.
  - **Priority: very high**. This affects the reliability of workload executions. Workloads cannot recover from the failure.

#### [CCS #398323] jsrun stability issues
  -  contact: Jack Morrison
  -  We see about 1% failure rate for jsrun when using it in quick succession over many tasks.  That failure rate seems to increase with shorter tasks, so might be a concurrency issue.  The action on this one is on me to follow up with some experiments.
  - possibly related to [CCS #399015]
  - TODO: plot failure rate against workload size.
  - **Priority: high**. This affects the reliability of workload executions. Failures are recoverable.

#### [CCS #398579] clarification on jsrun resource files
  -  contact: Thomas Papatheodore
  -  this issue with jsrun resource files has been acknowledges as bug: `-a` is not evaluated in their context.  Apparently that issue has been forwarded to IBM.
  - **Priority: low**. For the time being, we put a workaround in place.

### Closed

#### [CCS #398187] non-purged shared filesystem
  -  contact: Brian Smith
  -  We miss a  world-accessible shared filesystem on the compute nodes to use for software deployment (e.g., ZMQ) - all shared file systems are regularly purged.  
  - RESOLUTION: Brian installed a software dependency as system module (i.e., ZMQ), which helps for now - but this is likely to pop up again.  For the time being, we consider this issue closed.

#### [CCS #399012] clarification on jsrun resource files (2)
  - contact: George Markomanolis
  - resource files require uniform resources (cpu and gpu) over all resource sets, which limits the set of workloads we can execute.
  - reply: yes, needs to be uniform
  - RESOLUTION: look into [ERF](https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0/jsm/10.2/base/erf_format.html) as alternative resource specification format. This issue is closed.

#### [CCS #398324] jsrun limits (PID limits on batch nodes)
  -  contact: Jack Morrison
  -  We can only run a certain number of jsruns (~1k) until hitting a process limit (~4k - each jsrun instance needs multiple processes). Jack will look into the limit, and also investigate if jsrun can be used from compute nodes which should not have that limit.  We would prefer that second option, as that also makes it easier to load-balance our software framework.
  - **Priority: high**. This affects the scale at which RP can run workflows.
  - DONE: testing deployment of jsrun on nodes.
  - RESOLUTION: jsrun works on the compute nodes, we can scale out!  This is solved.
  - REOPEN: this still works in general, but breaks for consecutive jsrun invocations.

#### [CCS #398578] request for jsrun clarification
  -  contact: Thomas Papatheodore
  -  another issue with jsrun resource files where `0 gpus` lead to the allocation of all GPUs on the target node.  This is also accepted as a bug and apparently worked upon by IBM.
  - **Priority: medium**. It might affect running CPU/GPU-only CUs.
  - this appears to be [resolved](https://www.olcf.ornl.gov/for-users/system-user-guides/summit/summit-user-guide/#resolved-issues)
