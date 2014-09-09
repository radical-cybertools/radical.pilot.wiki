* **Release Manager:** AM


# Preparing a Release Candidate

* **Preconditions:** 
  * all Jenkins tests on `devel` pass (http://testing.saga-project.org:8080/)
* **Procedure:**
  1. merge `devel` into `master`
  2. merge `readthedocs` into `master`
  3. update version in `VERSION`
  4. tag that version in git
  5. push `master` and tag to github
  6. switch Jenkins to test from master
  7. if Jenkins tests fail: 
     * fix in `devel`
     * `GOTO 1`
  8. plan release   
  
# Preparing a Release

* **Preconditions:** 
  * if release is a milestone release: no open tickets for milestone
  * all Jenkins tests on `devel` pass (http://testing.saga-project.org:8080/)
* **Procedure:**
  1. merge `devel` into `master`
  2. merge `readthedocs` into `master`
  3. update version in `VERSION`
  4. tag that version in git
  5. push `master` and tag to github
  6. push to pypi: `python setup.py sdist upload`
  7. switch Jenkins to test from pypi
  8. if Jenkins tests fail: 
     * fix in `devel`
     * `GOTO 1`
  9. announce release   
  


