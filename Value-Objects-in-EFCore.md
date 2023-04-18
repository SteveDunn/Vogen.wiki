It is possible to use Value Objects in EFCore. Using VO structs is straightforward, and no converter is required. Using VO classes requires using the generated converter that generated when you add the `EFCore` conversion in the attribute, e.g.

```csharp
[ValueObject<string>(conversions: Conversions.EfCoreValueConverter)]
[Instance("NotSet", "[NOT_SET]")]
public partial class Name
{
}
```

Then, in your context, specify the conversion:

```csharp
    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.Entity<SomeEntity>(b =>
        {
            b.Property(e => e.Name).HasConversion(new Name.EfCoreValueConverter());
        });
    }

```

```csharp
public class SomeEntity
{
    public SomeId Id { get; set; } = null!; // must be null in order for EF core to generate a value
    public Name Name { get; set; } = Name.NotSet;
    public Age Age { get; set; }
}

```



For the scenario of There are some considerations though:

* if using a VO as a primary key, it needs to be a class
* you need to generate the temporary