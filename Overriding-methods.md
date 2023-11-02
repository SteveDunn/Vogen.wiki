## GetHashCode

If you supply your own `GetHashCode()`, then Vogen won't generate it.

## Equals

If you supply **any** override for any `Equals` methods, then Vogen won't generate any `Equals` methods, whether that be equals for the Value Object itself (e.g. `Equals(MyId myId)`, or equals for the underlying, e.g. `Equals(int underlying)`).

## ToString
If you supply your own, Vogen won't generate one.