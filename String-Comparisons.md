[DRAFT - not yet release] 

It is possible to specify how to treat the comparison of Value Objects that wrap strings.

In the `ValueObject` attribute, you can specify `stringComparison` parameter, which is one of:

```
    public enum StringComparisonGeneration
    {
        [DebuggerBrowsable(DebuggerBrowsableState.Never)]
        Unspecified = -1,
        CurrentCulture = 0,
        CurrentCultureIgnoreCase = 1,
        InvariantCulture = 2,
        InvariantCultureIgnoreCase = 3,
        Ordinal = 4,
        OrdinalIgnoreCase = 5,
    }
```