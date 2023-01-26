Testing source generators is tricky. You can't run the generators directly from code because it's the IDE that loads the generators, not your tests.

So the tests are in two solutions:

* In the **main solution**, there are [snapshot tests](https://github.com/VerifyTests/Verify) which create **in-memory projects** that exercise the generators using different versions of the .NET Framework.
These are slow to run because they use many different permutations of features and dozens of variations of configuration/primitive-type/C#-type/accessibility-type/converters, for example:
    * does it correctly generate a record struct with instances and normalization and a type converter and a Dapper serializer
    * does it correctly generate a class with no converters, no validation, and no serialization
    * does it correctly generate a readonly struct with a LinqToDb converter
    * etc. etc.

    (all tests run for each supported framework)

The snapshot tests in the IDE run in about 5 minutes. In the CI build, we set a `THOROUGH` flag which exercises more variations, and that can take up to **several hours**.

* In the **consumer solution**, the tests involve consuming the 'real' Vogen NuGet package and exercising it via _real_ C# code. To ensure it tests the latest version of Vogen, `test.ps1` first builds Vogen, then forces a NuGet package to be built locally with version `999.9.xxx`. These tests are much quicker to run. They verify the behaviour of created Value Objects, such as:
    * [Normalization](https://github.com/SteveDunn/Vogen/wiki/Normalization)
    * Equality
    * Hashing
    * ToString
    * Validation
    * Instance Fields

# FAQ
## I want to add a test, where is the best place for it?

Most tests involve checking two, maybe three, things: 
* checking that source generated is as expected (so the snapshot tests in the main solution)
* checking that behaviour of the change works as expected (so a test in the consumers solution)
* (maybe) - if you added/changed behaviour of the code that generates the source code (rather than just changing a template), then a unit test in the main solution

## How do I run the **thorough** testing mode?

As above, due to sheer number of variations/permutations, there is a _thorough mode_ which exercises more scenarios. Running `.\build.ps1` or `.\test.ps1` runs the thorough tests. To run **thorough tests** in the IDE, open the `SnapshotTests.csproj` and remove the condition here:

```xml
<PropertyGroup Condition="'$(Thorough)'=='true'">
    <DefineConstants>$(DefineConstants);THOROUGH</DefineConstants>
</PropertyGroup>
```

## I've changed the source that is generated and I now have snapshot failures, what should I do?

When the  tests are run, it uses snapshot tests to compare the current output to the expected output.
If your feature/fix changes the output, the snapshot tests will bring up your configured code diff tool, for instance, Beyond Compare, and
shows you the differences. You can accept the differences in that tool, or, if there's lot's of differences (and they're all expected!), you have various options depending on your platform and tooling. Those are [described here](https://github.com/VerifyTests/Verify/blob/main/docs/clipboard.md). 

Another option if you have thousands of snapshot differences is to automatically accept the changes as correct by uncommenting the `AutoVerify` lines in `SnapshotRunner` in the main project (~line 107):

```csharp
// verifySettings ??= new VerifySettings();
// verifySettings.AutoVerify();

```

