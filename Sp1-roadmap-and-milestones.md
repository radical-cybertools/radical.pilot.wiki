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
    * OK - API agreed upon
      * OK - incl. packaging und pypi
    * OK - DB backend agreed upon
    * ?? - first version of data model
    * ?? - coding framework in place
        * OK - api layer
        * OK - plugin scheduler / structure
        * ?? - interface to DB backend (rudimentary)
    * OK - dumb unit scheduler
    * OK - config file support
    * ?? - **demo:** 
        * OK - a local `easy_install` results in a 'functional' installation (see below)
        * ?? - UM, Pilot and CU representations can be created in the DB, from API calls.
* **MS2: November 15**
    * API layer pushes to DB
    * agent works on on one machine on FutureGrid
    * **one** agent pulls from DB
    * agent enacts
    * agent pushes state to DB
    * API pulls from DB
    * perf measurements of above
    * **demo:** 
        * submit 1 Pilot to india
        * run 1 bulk of 10 CUs on that pilot (CUs have constant runtime)
        * state pulling from application reports CU and Pilot states truthfully
        * performance for above is measured and reported routinely 
* **MS3: November 30**
    * multiple agents get notifications from DB
    * API layer gets notification from DB
    * non-dumb scheduling over multiple agents
    * reconnect to agents
    * integration with Troy
    * agent works on FG
    * perf measurements of bag-of-tasks use case
    * API documentation 
    * **demo:** 
        * submit 2 Pilot to india and 2 to sierra
        * run 10 bulks of 10 CUs (CUs vary in runtime)
        * after 5 bulks: disconnect / reconnect
        * state changes for pilots and CUs are delivered via notifications
        * performance for above is measured and reported routinely 
* **MS4: December 15**
    * documentation for API and Data Model
    * packaging / pypi
    * examples
    * performance of components is measured and **understood**
    * performs as well as BigJob
    * multiple UnitManagers, multiple Pilots, Pilots on several UMs
    * can replace BigJob as Troy backend
    * can run bag of tasks O(100) tasks
    * **demo:** 
        * submit 4 Pilot to india and 4 to sierra
        * create 2 UnitManagers with 4 pilots each
        * run 20 bulks of 100 CUs (CUs vary in runtime)
        * after 10 bulks: disconnect / reconnect
        * state changes for pilots and CUs are delivered via notifications
        * performance for above is measured and reported routinely 
