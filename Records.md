Vogen supports records (`record class` and `record struct`). Things to note are:

## ToString
Vogen overrides `ToString`. The implementation of `ToString` in `record` (`class` - not `struct`) enumerates fields and properties which causes a problem in Vogen if the type is not initialized (for instance, if it's being converted or deserialized from JSON)

Note that if you want to override `ToString` yourself, i.e. to override what the C# compiler generates **and** to override what Vogen generates, then seal the method (C# 10 onwards), e.g.

`public override sealed string ToString() => "!!"`

## With
Vogen supports `with`. However, Vogen generally just has one property, `Value`, but using `with` is still supported and will still run normalization and validation

## Primary Constructors
Primary constructors can't be used. Vogen is primarily focused on wrapping a single underlying type. When a primary constructor is used, e.g.

```csharp
[ValueObject]
public partial record Age(int Value1, string Value2);
```
We get the following compilation error:
`error CS8862: A constructor declared in a record with parameter list must have 'this' constructor initializer.`

That compilation error is rather cryptic, so we'll improve the analyzer to spot primary constructors and give a better error message.

Primary constructors break Vogen's constraint of everything is created via the `From` method.

## `Value` property changes
_(this is hidden from the API; users never **set** the Value property)_

To support records, an `init` was added to the generated `Value` property.

This was required to support the `with` concept, e.g. given the following

```csharp
[ValueObject]
public partial record class MyRecord
{
}
```
Using it like this creates compilation errors:
```csharp
        MyRecord r = MyRecord.From(123);

        MyRecord r2 = r with
        {
            Value = 2
        };
```

`error CS0200: Property or indexer 'MyRecord.Value' cannot be assigned to -- it is read only`

The `init` in the `Value` property can only be used via the `with` mechanism (as the `new Foo { Value = 123 }` would cause analyzer errors).

`init` does all of the things that `From` does:
* null checks if needed
* run validation
* run normalization
