### Outline

* **Development team:** Ole, AndreM, Ashley, Antons.
* **Dev meeting:** Tuesday, 3pm - 4pm EST.
* **Release date:** Dec 15, 2013.


### Responsibilities

* **Ole**
  * data model
  * interaction / abstraction of DB backend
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
  * demos, examples
* **Antons** 
  * adapt pilot agent for Cray
  * support for unit tests
  * performance testing (micro benchmarks, full stack testing, compare to BigJob)
* Ashley**
  * unit manager scheduling plugins


### Milestones:

* **MS1: October 30**
  * API agreed upon
  * DB backend agreed upon
  * first version of data model
  * coding framework in place
    * api layer
    * plugin scheduler / structure
    * interface to DB backend (rudimentary)
  * dumb unit scheduler
* **MS2: November 15**
  * API layer pushes to DB
  * agent pulls from DB
  * agent enacts
  * agent pushes state to DB
  * API pulls from DB
  * perf measurements of aboce

