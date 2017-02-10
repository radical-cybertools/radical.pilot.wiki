**Author**: IB

**Release Version Number**: v0.45

**Projects included in release**: radical.pilot, radical.utils, saga-python

**Summary**: This release includes a roll-up of accumulated bugfixes (on devel), and several features still to be merged.

SAGA branches: OSG optimization, slurm_bulk, torque_bulk, cobalt adaptor

RP branches: active fix branches (may already be in devel, branches need cleaned)

Already merged: Analytics backporting, ORTElib (for Cray)

**Target Date**: Wed 15-Feb-2017

**Actual Date**: _TBC_

**Scope**:

RP issues: https://github.com/radical-cybertools/radical.pilot/issues?q=is%3Aissue%20milestone%3A0.45

RP PRs: https://github.com/radical-cybertools/radical.pilot/pulls?&q=is%3Apr%20milestone%3A0.45

RU issues: https://github.com/radical-cybertools/radical.utils/issues?q=is%3Aissue%20milestone%3A0.45

RU PRs: https://github.com/radical-cybertools/radical.utils/pulls?&q=is%3Apr%20milestone%3A0.45

SAGA issues: https://github.com/radical-cybertools/saga-python/issues?q=is%3Aissue%20milestone%3A0.45

SAGA PRs: https://github.com/radical-cybertools/saga-python/pulls?&q=is%3Apr%20milestone%3A0.45


**Actions**:

* (AM) Review state of branches, merge/delete as needed
* (AM) Tag release candidate
* (AM) Draw up test matrix googlesheet & circulate
* (All) Execute tests prior to group meeting Mon 13-Feb-2017
* (IB + AM) Review ticket log and label with milestones
* (AM) Create tickets for current untracked / email thread work
* (MM) Create a PR for cobalt branch

**Notes**: First release under the [new process](Release-Planning-Process), so scope is not fully defined some tickets have been completed and merged to devel that may not be tagged for this release.  We take the current state of devel as a baseline for the release, plus the items detailed in the scope above.