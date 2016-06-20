  * huddle on improving RP usability
    * motivation: tutorial, summer school (500 people -> mongodb instances)
    * polar science group: 250k *long running* jobs
      * -> reliability
    * reliability: can be quantified
    * usability: less so, but can prioritized
    * docs: faq, error messages, what-if, how-to
    * Ming/Shawn: less info: tell me what to put where, press 'run'
    * Antons    : have MongoDB installed as part of RP?
      * TODO AM : investigate options
      * use an mlab DB *only* for `getting_started.py`
      * TODO MT: investigate an automated mlab setup
    * level of knowledge user needs to know in order to use RP
      * there is no normative user :/
    * error messages
      * errors are in wrong place (remote logs)
      * same holds for other information -> post mortem
      * write a `root_cause_error.txt`
      * raise errors early
      * error should contain suggestion on how to fix / what to do --> but they are mostly bugs :/
      * example: #1040 
        * `LRMS has no nodes left to run units`
        * `LRMS has no nodes left to run units: please increase pilot size`
      * we should collect user experiences and feedback
      * Shawn : play the novice   user: what message / guidance do I want?
      * Antons: play the average  user: what message do I want?
      * Vivek : play the advanced user: same...
    * getting started: not only **how**, but importantly **why** (TODO Ming, Iannis)
    
* for now: focus on *"Getting Started"*
  * Tickets for documentation
  * suggest improvements for error messages
  * links to `Installation` and `Quickstart` in Introduction


