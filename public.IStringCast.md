`interface public.IStringCast`

Requires the override of a string caster.

# Methods

- `public cast string();`

# Examples

Class `Foo` implicitly implements `IStringCast` due to the correct implementation of `public cast string()`. `Foo` can be used in places where `IStringCast` is expected.

```
class Foo {
    int value;

    public Foo(this.value) {}

    public cast string() { return value as string + "test"; }
}

void debugLog(IStringCast value) {
    println("Debug Log:" + value as string);
}

void main() {
    debugLog(new Foo(1337));
}

// output:
// Debug Log: 1337test
```