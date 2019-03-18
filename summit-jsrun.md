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

#### [CCS #??????] jsrun failes on concurrent execution
```
Dear Summit support, 

unfortunately, we seem to hit  a new jsrun problem.
I am fairly confident that this only popped up very
recently, like a week ago, since we did see successful
runs in that mode in the past.

A demonstrator for the problem is provided in 
`/gpfs/alpine/bip178/scratch/merzky1/issue_399015/runme3/`.  
You will see a `test.bsub` script there, which, when 
submitted, runs two shell scripts: `test_fg.sh`  runs twice, 
followed by `test_fg.sh`.  Both scripts run the same set of 
jsrun commands with a set of ERF resource files.  Those ERF 
files result from a trace of our test workloads, and 
represent a heterogeneous bag of tasks.  In this reproducer 
we just run `sleep 1` to speed things up, but the failure 
mode seems independent of the application workload.

The first script (`test_fg.sh`) executes the jsruns 
sequentially, and that succeeds as expected.  We perform 
a second run, to show that the script itself leaves the 
allocation in a viable state.

The second script (`test_bg.sh`) runs some of the jsruns 
concurrently, then waits for them to finish, then runs a 
couple more concurrently, and so on.  This mode mails.

We see two different failure modes: (a) one of the jsruns 
hangs, the `wait` never returns.  This is shown in the 
outputs `test.301459.err` and `test.301460.err`: in both 
cases the job is killed as it times out.

The second error mode results in jsrun raising the error 
`Error: Remote JSM server is not responding on host batch403-18-2019 08:24:20:151 30425 main: Error initializing RM connection. Exiting.`.  
After that error, no subsequent jsrun will succeed, they 
all raise the same error message.    An example for this 
mode is left in `test.301458.err`.

Note that the error happens on any random subset of the 
jsrun's, which lets us believe that they are not related 
to the specificities of the respective ERF files.  But I 
did not attempt to investigate that more closely, please 
let me know if you want me to try to simplify the ERF 
files to tighten the setup.

We would be happy to get advise on how to proceed.  Please 
let us know if you have additional questions on the workload 
or on our jsrun usage.

Best regards, Andre.
```
  - PRIORITY: **critical** This disables any reasonable RP execution on summit.


#### [CCS #398323] jsrun stability issues
  -  contact: Jack Morrison
  -  We see about 1% failure rate for jsrun when using it in quick succession over many tasks.  That failure rate seems to increase with shorter tasks, so might be a concurrency issue.  The action on this one is on me to follow up with some experiments.
  - possibly related to [CCS #399015]
  - TODO: plot failure rate against workload size.
  - PRIORITY: **high**. This affects the reliability of workload executions. Failures are recoverable.


#### [CCS #398579] clarification on jsrun resource files
  -  CONTACT: Thomas Papatheodore
  -  this issue with jsrun resource files has been acknowledges as bug: `-a` is not evaluated in their context.  Apparently that issue has been forwarded to IBM.
  - PRIORITY: **low**. For the time being, we put a workaround in place.
  - RESOLUTION: RP switched to ERF and thus avoids `-a`.  We left the ticket open.


### [no ticket] jsrun core index is off
  - from the [user guide](https://www.olcf.ornl.gov/for-users/system-user-guides/summit/summit-user-guide/#open-issues):
```
jsrun explicit resource file (ERF) allocates incorrect resources
When using an ERF that requests cores on a compute node’s second socket (hardware threads 88-171), the set of cores allocated on the second socket are shifted upwards by (1) physical core.

For example:
The following ERF requests the first physical core on each socket:

2 : {host: * ; cpu: {0-3},{88-91}}
jsrun currently shifts the second socket’s allocation by (1) physical core, allocating 92-95 instead of the specified 88-91.

$ jsrun --erf_input ERF_filename js_task_info | sort
 
Task 0 ( 0/2, 0/2 ) is bound to cpu[s] 0-3 on host h36n03 with OMP_NUM_THREADS=1 and with OMP_PLACES={0:4}
 
Task 1 ( 1/2, 1/2 ) is bound to cpu[s] 92-95 on host h36n03 with OMP_NUM_THREADS=1 and with OMP_PLACES={92:4}
```
  - we hit an issue similar to this: the specifying the *first* physical core in an ERF spec causes an error (sometimes fatal to the session).  We currently work around this by marking that core as `down`, which limits the set of workloads we can run, but otherwise works as expected.  We don't see the error cited above
  - PRIORITY: low. For the time being, we put a workaround in place.  Should we open a ticket?


### Closed

#### [CCS #399015] jsrun segfault and failure
  - contact: George Markomanolis
  - jsrun dumped core on a unit, all subsequent jsruns fail, even in new pilot instances, as they fail to contact the PMIx layer.
  - reproducer provided
  - DONE: test reproducibility with multiple users - issue was confirmed, reproducer is viable.
  - **PRIORITY: very high**. This affects the reliability of workload executions. Workloads cannot recover from the failure.
  - RESOLUTION: this disappeared with the switch to ERF.  The issue was closed.

#### [CCS #398324] jsrun limits (PID limits on batch nodes)
  -  contact: Jack Morrison
  -  We can only run a certain number of jsruns (~1k) until hitting a process limit (~4k - each jsrun instance needs multiple processes). Jack will look into the limit, and also investigate if jsrun can be used from compute nodes which should not have that limit.  We would prefer that second option, as that also makes it easier to load-balance our software framework.
  - PRIORITY: **high**. This affects the scale at which RP can run workflows.
  - DONE: testing deployment of jsrun on nodes.
  - RESOLUTION: jsrun works on the compute nodes, we can scale out!  This is solved.
  - REOPEN: this still works in general, but breaks for consecutive jsrun invocations.
  - RESOLUTION: this turned out to be unrelated to execution of jsrun on compute nodes, also happens on batch nodes now. - issue closed.



#### [CCS #398187] non-purged shared filesystem
  -  contact: Brian Smith
  -  We miss a  world-accessible shared filesystem on the compute nodes to use for software deployment (e.g., ZMQ) - all shared file systems are regularly purged.  
  - RESOLUTION: Brian installed a software dependency as system module (i.e., ZMQ), which helps for now - but this is likely to pop up again.  For the time being, we consider this issue closed.


#### [CCS #399012] clarification on jsrun resource files (2)
  - contact: George Markomanolis
  - resource files require uniform resources (cpu and gpu) over all resource sets, which limits the set of workloads we can execute.
  - reply: yes, needs to be uniform
  - RESOLUTION: look into [ERF](https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0/jsm/10.2/base/erf_format.html) as alternative resource specification format. This issue is closed.

#### [CCS #398578] request for jsrun clarification
  -  contact: Thomas Papatheodore
  -  another issue with jsrun resource files where `0 gpus` lead to the allocation of all GPUs on the target node.  This is also accepted as a bug and apparently worked upon by IBM.
  - **Priority: medium**. It might affect running CPU/GPU-only CUs.
  - RESOLUTION: this appears to be [resolved](https://www.olcf.ornl.gov/for-users/system-user-guides/summit/summit-user-guide/#resolved-issues)
