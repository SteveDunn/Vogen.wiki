Testing source generators is tricky. You can't run the generators directly from code because it's the IDE that loads the generators, not your tests.

So the tests are in two solutions

* In the main solution, there are [snapshot tests](https://github.com/VerifyTests/Verify) which create in-memory projects that exercise the generators using different versions of the .NET Framework.

* In the consumer solution, the tests involve consuming the 'real' Vogen NuGet package and exercising it via real C# code. To ensure it tests the latest version of Vogen, `test.ps1` first builds Vogen, then forces a NuGet package to be built locally with version `999.9.xxx`.

Snapshot testing can take a long time; there are dozens of variations of configuration/primitive-type/C#-type/accessibility-type/converters. The snapshot tests in the IDE run in about 5 minutes. In the CI build, we set a `THOROUGH` flag which exercises more variations, and that can take up to 30 minutes.

The consumer tests verify the behaviour of created Value Objects, such as:
* [Normalization](https://github.com/SteveDunn/Vogen/wiki/Normalization)
* Equality
* Hashing
* ToString
* Validation
* Instance Fields


## Large
These are mostly slow running snapshot tests. They are slow running because they use many different permutations of features, for example:
* does it correctly generate a record struct with instances and normalization and a type converter and a Dapper serializer
* does it correctly generate a class with no converters, no validation, and no serialization
* does it correctly generate a readonly struct with a LinqToDb converter
* etc. etc.

All tests run each supported frameworks.

# FAQ
## I want to add a test, where is the best place for it?

Most tests involve checking two, maybe three, things: 
* checking that source generated is as expected (so the snapshot tests in the main solution)
* checking that behaviour of the change works as expected (so a test in the consumers solution)
* (maybe) - if you added/changed behaviour (rather than just changing a template), then a unit test in the main solution

## How do I run the **thorough** testing mode?

As above, due to sheer number of variations/permutations, that there is a _thorough mode_ which exercises more scenarios. Running `.\build.ps1` or `.\test.ps1` runs the thorough tests. To run thorough tests in the IDE, open the `SnapshotTests.csproj` and remove the condition here:

```xml
<PropertyGroup Condition="'$(Thorough)'=='true'">
    <DefineConstants>$(DefineConstants);THOROUGH</DefineConstants>
</PropertyGroup>

```