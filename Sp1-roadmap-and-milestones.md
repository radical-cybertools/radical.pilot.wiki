### [Sinon.SP1](SP1) Development

* **Development team:** Ole, AndreM, Ashley, Antons.
* **Dev meeting:** Tuesday, 3pm - 4pm EST.
* **Release date:** Dec 15, 2013.


### Responsibilities

* **Ole**
    * data model
    * interaction / abstraction of DB backend (business logic)
    * pilot agent
        * pull from DB
        * notifications from DB
    * documentation
    * packaging / pypi
* **Andre**
    * API layer
    * API - to - DB interactions
        * push to DB
        * notifications from DB
    * documentation
    * provisioning
    * demos, examples
* **Antons** 
    * adapt pilot agent for Cray
    * support for unit tests
    * performance testing (micro benchmarks, full stack testing, compare to BigJob)
* **Ashley**
    * unit manager scheduling plugins


### Milestones:

* **MS1: October 30**
    * API agreed upon
      * incl. packaging und pypi
    * DB backend agreed upon
    * first version of data model
    * coding framework in place
        * api layer
        * plugin scheduler / structure
        * interface to DB backend (rudimentary)
    * dumb unit scheduler
    * config file support
* **MS2: November 15**
    * API layer pushes to DB
    * agent works on on one machine on FutureGrid
    * **one** agent pulls from DB
    * agent enacts
    * agent pushes state to DB
    * API pulls from DB
    * perf measurements of above
* **MS3: November 30**
    * multiple agents get notifications from DB
    * API layer gets notification from DB
    * non-dumb scheduling over multiple agents
    * reconnect to agents
    * integration with Troy
    * agent works on FG/XSEDE (incl. Cray)
    * perf measurements of bag-of-tasks use case
    * API documentation 
* **MS4: December 15**
    * documentation for API and Data Model
    * packaging / pypi
    * examples
    * performance of components is measured and **understood**
    * performs as well as BigJob
    * multiple UnitManagers, multiple Pilots, Pilots on several UMs
    * can replace BigJob as Troy backend
    * can run bag of tasks O(100) tasks
