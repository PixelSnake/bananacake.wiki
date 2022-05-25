`interface public.IStringCast`

Requires the override of a string caster.

# Methods

- `public cast string();`

# Examples

The following class implicitly implements `IStringCast` due to the correct implementation of `public cast string()`. `Foo` can be used in places where `IStringCast` is expected.

```
class Foo {
    int value;

    public Foo(this.value) {}

    public cast string() { return value as string + "test"; }
}
```