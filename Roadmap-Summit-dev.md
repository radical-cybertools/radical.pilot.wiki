Support for Summit will be incremental both in terms of scale and heterogeneity.

## Main activities:
* Scheduler: led by VB
* Launch method: led by AM
* SAGA connector: led by IP

## Phase 1 -- October 16
* Iterate on LSF connector enabling job submission to Summit via SAGA
* Create a static virtual environment to bootstrap RP on Summit
* Enable the current default scheduler of RP to schedule 1 task on 1 node
* Enable the current default executor of RP to use JSRUN to launch 1 task on 1 node.

### Software Elements which need testing/adaptation:

* SAGA
  * LSF-adaptor
* RP
  * bootstrapper (pre-execs)
  * LRMS
  * Scheduler
  * Launch Method (jsrun)
  * Spawner (likely needs no change)
