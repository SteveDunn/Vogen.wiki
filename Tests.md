Tests are broken into Small, Medium, and Large tests. They are organised by 'speed of feedback' as [described by Google](https://testing.googleblog.com/2010/12/test-sizes.html).

## Small
These tests run very quickly. They test internal behaviour of the types that generate source code.

There are test for verifying the behaviour of created Value Objects, such as:
* [Normalization](https://github.com/SteveDunn/Vogen/wiki/Normalization)
* Equality
* Hashing
* ToString
* Validation
* Instance Fields

## Medium
These tests run more slowly. They test serialization and conversion and have some [snapshot tests](https://github.com/VerifyTests/Verify) (a test writes output to a file and the contents of the file is verified with a known-to-be-correct file).

## Large
These are mostly slow running snapshot tests. They are slow running because they use many different permutations of features, for example:
* does it correctly generate a record struct with instances and normalization and a type converter and a Dapper serializer
* does it correctly generate a class with no converters, no validation, and no serialization
* does it correctly generate a readonly struct with a LinqToDb converter
* etc. etc.

All tests run each each supported frameworks.

# FAQ
## I want to add a test, where is the best place for it?
It depends on the speed of the test.  Fast tests go in Small, slower tests go in Medium, and slow tests go in Large.
Next, each test project is roughly organised by feature (or behaviour), for instance, in the small tests, we have tests grouped for 'normalizing'. And other tests for 'creation', and others for 'equality'.