### Unit tests

### Integration tests

_The integration tests are in review, [pull request #222](https://github.com/ocadotechnology/aimmo/pull/222),_



#### Setuptool

For integration test _setuptool_ works differently than the usual automatic package discovery. The test_suite automatic discovery looks for "test_" prefix methods. The automatic test suite is also looking for the corresponding file in the actual package, thus we need a _custom_test_suit_ method to run the tests. 

For more information this link may be [helpful](https://setuptools.readthedocs.io/en/latest/).

```python
def custom_test_suite():
    return unittest.TestLoader().discover('tests', pattern='test_*.py')

setup(
    [...]
    test_suite="setup.custom_test_suite",
    [...]
)
```

### Coverage