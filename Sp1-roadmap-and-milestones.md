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
    * OK - first version of data model
    * OK - coding framework in place
        * OK - api layer
        * OK - plugin scheduler / structure
        * OK - interface to DB backend (rudimentary)
    * OK - dumb unit scheduler
    * OK - config file support
    * OK - **demo:** 
        * OK - a local `easy_install` results in a 'functional' installation (see below)
        * OK - UM, Pilot and CU representations can be created in the DB, from API calls.
* **MS2: November 15**
    * OK - API layer pushes to DB
    * OK - agent works on on one machine on FutureGrid
    * OK - **one** agent pulls from DB
    * OK - agent enacts
    * OK - agent pushes state to DB
    * OK - API pulls from DB
    * ?? - perf measurements of above
    * **demo:** 
        * OK - submit 1 Pilot to india
        * OK - run 1 bulk of 10 CUs on that pilot (CUs have constant runtime)
        * OK - state pulling from application reports CU and Pilot states truthfully
        * ?? performance for above is measured and reported routinely 
* **MS3: November 30**
    * OK - multiple agents get notifications from DB
    * ?? - API layer gets notification from DB
    * ?? - non-dumb scheduling over multiple agents
    * OK - reconnect to agents
    * OK - integration with Troy
    * OK - agent works on FG
    * ?? - perf measurements of bag-of-tasks use case
    * OK - API documentation 
    * **demo:** 
        * OK - submit 2 Pilot to india and 2 to sierra
        * OK - run 10 bulks of 10 CUs (CUs vary in runtime)
        * OK - after 5 bulks: disconnect / reconnect
        * ?? - state changes for pilots and CUs are delivered via notifications
        * ?? - performance for above is measured and reported routinely 
* **MS4: December 15**
    * OK - documentation for API and Data Model
    * OK - packaging / pypi
    * OK - examples
    * ?? - performance of components is measured and **understood**
    * OK - performs as well as BigJob
    * OK - multiple UnitManagers, multiple Pilots, Pilots on several UMs
    * ?? - can replace BigJob as Troy backend
    * OK - can run bag of tasks O(100) tasks
    * **demo:** 
        * OK - submit 4 Pilot to india and 4 to sierra
        * OK - create 2 UnitManagers with 4 pilots each
        * ?? - run 20 bulks of 100 CUs (CUs vary in runtime)
        * OK - after 10 bulks: disconnect / reconnect
        * ?? - state changes for pilots and CUs are delivered via notifications
        * ?? - performance for above is measured and reported routinely 
    * **Addendum**: This milestone is delayed until Sinon can support Troy demos 1 and 2, on Futuregrid.  That will define Sinon's readiness for a RC1.
* **MS5: February 11**
    * ?? - Sinon can replace BigJob-as-is, within the Radical, i.e. it provides the same functionality as bigjob, as used by:
        * ?? - Ashley's benchmark scripts
        * ?? - Anjani's experiments
        * OK - Troy 
        * NA - Aimes
        * ?? - Affinity Implementation
        * ?? - "Workflow" scripts that use BJS [needs discussing]
    * the respective stakeholders decide when this milestone is met, and collaborate on the respective demos
    * ability to replace BJ means that it is usable by the respective user
    * required features: 
        * ?? - reliable and simple deployment on local machines and on FutureGrid / XSEDE (alamo, sierra, india, hotel; possibly stampede, lonestar)
        * OK - performance comparable to BigJob (or faster, obviously)
        * ?? - no major (show-stopping) tickets by 2 weeks after Tutorial / hand-over to Radical users
        * OK - Vishal's use case can be run with BJS, where Sinon replaces BJ
        * OK - Troy can reliably use multiple pilots, many CUs, for its demo-3 (https://github.com/saga-project/troy/wiki/Roadmap#final-demo-demo-3)
        * OK - data staging is considered to be performed out-of-band, e.g. via SAGA-Python / BJS
        * OK - supported functionality (as per above) is documented, and covered by unit tests.
* **MS6: March 15**
    * Focus on Data Capabilities, stability
    * ?? - Sinon has basic data management capabilities, short of PilotData
        * CU level data staging
        * support for $HOME or equivalent
    * ?? - ticket queue is under control
* **MS7: July 17, 2014**
    * [[MS-7]]
    * ?? - Sinon can replace BigJob as research vehicle, within the Radical, i.e. it is deemed fit for current **and upcoming** research projects, such as
        * ?? - Mark's work on workflows and pilot data
        * ?? - Ashley's work on Scheduling
        * ?? - Matteo's work on Federation
        * ?? - Andre's work on Application Modeling
    * the respective stakeholders decide when this milestone is met, and collaborate on the respective demos
* **MS8: August 15**
    * [[MS-8]]
    * ?? - Focus on
        * ?? - documentation
        * ?? - tutorials
        * ?? - examples
        * ?? - packaging
