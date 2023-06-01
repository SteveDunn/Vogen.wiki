A type can have predefined 'instances'. For examples

```c#
    [ValueObject(typeof(float))]
    [Instance("Freezing", 0.0f)]
    [Instance("Boiling", 100.0f)]
    [Instance("AbsoluteZero", -273.15f)]
    public readonly partial struct Centigrade
    {
        public static Validation Validate(float value) =>
            value >= AbsoluteZero.Value ? Validation.Ok : Validation.Invalid("Cannot be colder than absolute zero");
    }
```

An `Instance` attribute is a name and value. The name can be any valid C# name, and the value can either be a value matching the underlying type, or a string that will be converted to the underlying type.

For `DateTime`, the instance value _can_ be specified in ticks, although it's better to create them explicitly. When using ticks, the resulting value is a `DateTime` in UTC, i.e.

`new DateTimeOffset([the ticks supplied], TimeSpan.Zero);`

This may cause problems if you later serialize/deserialize
