## Data test setup.

[Data tests](https://github.com/zero323/pyspark-stubs/tree/master/test-data/unit) piggy-back on top of MyPy internal utilities.

To make them work properly we need:

- `MYPY_TEST_PREFIX` variable pointing to `pyspark-stubs` root.
- `MYPYPATH` variable point to `third_party/3` subdirectory.

Combined we have to run `pytest` in a setup equivalent to

```
MYPY_TEST_PREFIX=$PWD MYPYPATH=$PWD/third_party/3 pytest
```

See [Travis configuration](https://github.com/zero323/pyspark-stubs/blob/master/.travis.yml) for details.

### Speeding-up data tests.

Unfortunately data test are very slow. However, they're not computationally intensive are parallelize well.


[pytest-xdist](https://pypi.org/project/pytest-xdist/) does a pretty good job here. For example the following

```
MYPY_TEST_PREFIX=$PWD MYPYPATH=$PWD/third_party/3 pytest -n 8
```
will run tests with eight concurrent jobs.

### Testing against Spark examples

CI pipeline tests the code against [Spark examples](https://github.com/apache/spark/tree/master/examples/src/main/python).

To do that we first [clone Spark](https://github.com/zero323/pyspark-stubs/blob/da4e8872e16fda307539b2ba14b7a14df1a28258/.travis.yml#L11) and then [patch](https://github.com/zero323/pyspark-stubs/blob/da4e8872e16fda307539b2ba14b7a14df1a28258/.travis.yml#L12) in case of unsupported (won't fix) features.  

