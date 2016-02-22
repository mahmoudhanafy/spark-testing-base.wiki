This module enables you to check if two DataFrames are equal. It also provides an easy way to get `SparkContesxt` and `sqlContext`.

`SparkContext` and `SqlContext` are initialized before all testcases, So you can access them inside any test case.

There are two main methods:

1. `equalDataFrames(expected: DataFrame, result: DataFrame)` 

2. `approxEqualDataFrames(expected: DataFrame, result: DataFrame, tol: Double)` 