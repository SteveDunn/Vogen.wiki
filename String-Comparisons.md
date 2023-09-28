[DRAFT - not yet released] 

It is possible to specify how to treat the comparison of Value Objects that wrap strings when using `GetHashCode` or `Equals`, and when specifying an `EqualityComparer` when using them as keys in a collection.

In the `ValueObject` attribute, you can specify the `stringComparison` parameter, which is one of:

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

As with strings, the Value Object itself doesn't change. `GetHashCode` is different for two objects with different strings if you don't specify a comparer.

```csharp
MyString s1 = MyString.From("abc");
MyString s2 = MyString.From("ABC");

// different
s1.GetHashCode().Should.NotBe(s2.GetHashCode());

// same
s1.GetHashCode(StringComparison.OrdinalIgnoreCode).Should.Be(s2.GetHashCode(StringComparison.OrdinalIgnoreCode));
```

For storing in a dictionary, you can ask for an equality comparer, e.g.

`Dictionary<MyString, int> d = new(MyString.EqualityComparerFor(StringComparison.OrdinalIgnoreCase))`


