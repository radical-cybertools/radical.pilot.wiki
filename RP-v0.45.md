**Author**: IB

**Release Version Number**: v0.45

**Projects included in release**: radical.pilot, radical.utils, saga-python

**Summary**: This release includes a roll-up of accumulated bugfixes (on devel), and several new features.

SAGA branches: OSG optimization, slurm_bulk, torque_bulk, cobalt adaptor

RP branches: active fix branches (may already be in devel, branches need cleaned)

RU branches: radical-stack-clone

Already merged: Analytics backporting, ORTElib (for Cray)

**Target Date**: Wed 15-Feb-2017

**Actual Date**: Tue 28-Feb-2017

**Scope**:

  - [Issues](https://github.com/issues?&q=is%3Aissue+user%3Aradical-cybertools+milestone%3A0.45)
  - [PRs](https://github.com/pulls?&q=is%3Apr+user%3Aradical-cybertools+milestone%3A0.45)

**Actions**:

  * [x] **AM** Review state of branches, merge/delete as needed
  * [x] **AM** Tag release candidate
  * [x] **AM** Draw up test matrix googlesheet & circulate
  * [x] **All** Execute tests prior to group meeting Mon 13-Feb-2017
  * [x] **IB + AM** Review ticket log and label with milestones
  * [x] **AM** Create tickets for current untracked / email thread work
  * [x] **MM** Create a PR for cobalt branch

**Notes**: First release under the [new process](Release-Planning-Process), so scope is not fully defined some tickets have been completed and merged to devel that may not be tagged for this release.  We take the current state of devel as a baseline for the release, plus the items detailed in the scope above.

Two release candidates were tested:

0.45.RC1 : Created 13-Feb-2017 [testing spreadsheet](https://docs.google.com/spreadsheets/d/1btK1mNdOnEFxDwpDl7tDCoQ0GpNM3CsSSZlDYAYG6I0/edit#gid=802012857)
0.45.RC2 : Created 20-Feb-2017 [testing spreadsheet](https://docs.google.com/spreadsheets/d/1btK1mNdOnEFxDwpDl7tDCoQ0GpNM3CsSSZlDYAYG6I0/edit#gid=802012857)