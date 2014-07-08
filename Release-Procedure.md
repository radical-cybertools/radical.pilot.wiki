* **Release Manager:** AM


# Preparing a Release Candidate

* **Preconditions:** 
  * all Jenkins tests on `devel` pass (http://testing.saga-project.org:8080/)
* **Procedure:**
  1. merge `devel` into `master`
  2. update version in `VERSION`
  3. tag that version in git
  4. push `master` and tag to github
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
  2. update version in `VERSION`
  3. tag that version in git
  4. push `master` and tag to github
  5. push to pypi: `python setup.py sdist upload`
  6. switch Jenkins to test from pypi
  7. if Jenkins tests fail: 
     * fix in `devel`
     * `GOTO 1`
  8. announce release   
  


