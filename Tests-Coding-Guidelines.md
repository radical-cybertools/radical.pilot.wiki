# RADICAL-Cybertools unit tests coding style
Unit tests, similarly to development code, follow the development guidelines of RADICAL-Pilot as documented [here](https://github.com/radical-cybertools/radical.pilot/wiki#development)

In addition to those guidelines, the following are in effect for writing unit tests. This is based on Python's `unittest` module ([docs](https://docs.python.org/3/library/unittest.html)), information gathered by [Python Guide docs](https://docs.python-guide.org/writing/tests/), [Pytest docs](https://docs.pytest.org/en/latest/unittest.html), [online examples](https://www.freecodecamp.org/news/an-introduction-to-testing-in-python/) and the personal preferences of the development team as of May 2020.

## Tests organization
The tests folder tree is organized under the `tests` folder. For each module there is a folder named `test_*`, where `*` is the component under test. Finally, there are folders for unit and integration tests. A unit test for a specific class contains in the filename the name of the tested class after `test_`. For example:
```
tests/
│
├── test_scheduler/
│   └── __init__.py
|   |
|   └── test_unit/
|       |
|       └── test_base.py
```

Each unit test has a single class. This class is named after the component it tests, for example `TestContinuous` for testing the continuous scheduler of RP. In addition the following guidelines are in place:
- Unit tests should import the `TestCase` class from `unittest`, for example:
```python
from unittest import TestCase
```
- Unit tests should inherit from `TestCase`:
```python
class SimpleTestClass(TestCase):
```
- A single class method should be tested by each test class method. All other should be mocked like:
```python
    # --------------------------------------------------------------------------
    #
    @mock.patch.object(Continuous, '__init__', return_value=None)
    @mock.patch.object(Continuous, '_configure', return_value=None)
    def test_find_resources(mocked_init, mocked_configure):
```
- Each unit test should define a `setUp` method and utilize it to get its test cases from the `test_cases` folder. This method can be generalized between tests of the same component.
- Each unit test is responsible to tear down the test and remove any logs, profiles or any other file created because of the test by defining a `tearDown` method.
- In some cases, the output of a method should be changed to provide a meaningful unit test. If that is the case the test should set the environment variable `'RP_UNIT_TESTING'` to `'TRUE'` by adding the following line:
```python
os.environ['RP_UNIT_TESTING'] = 'TRUE'
```
- Unit tests methods should use assertion methods and not `assert` as defined in [`TestCase` documentation](https://docs.python.org/3/library/unittest.html#unittest.TestCase):


## Executing tests

We run unit tests using `pytest` from the repo's root folder, for example:
```bash
pytest -vvv tests/
```
