# Dealing with errors

So far, errors have been handled by throwing exceptions corresponding to an immediate issue, e.g. an undefined variable or incompatible types. This means that only one error can be returned at a time, potentially leading to a large number of required re-runs until all errors are fixed.

**From now on, every method that may result in an error, must return an `IEnumerable<Result>`**. Extension methods for easier result processing can be found in `ResultExtensions.cs`.

## How to emit results and errors

A method that will potentially result in an error has return type `IEnumerable<Result>`.

At the very top of the method body, in case a true/false result is expected, it will specify how the bool result shall be interpreted by yielding a `ResultSense` object, e.g. `yield return ResultSense.FalseDominates`. The result sense specifies which value of potentially multiple bool results will determine the overall result of a method and what should be used as the default value.

### Method structure

1. Specify result sense, e.g. `yield return ResultSense.FalseDominates`
2. Return a result, e.g. `yield return Result.True` or an error, e.g. `yield return new FooError(...)`

### Result sense

These are all possible result senses and their corresponding behavior:

|Sense|Result|Default|
|-|-|-|
|FalseDominates|False dominates all others|True|
|TrueDominates|True dominates all others|False|
|First|First result|False|
|Last|Last result|False|

## Example

```cs
private static IEnumerable<Result> FulfillsFunctionOverride(FunctionType prototypeFunc, FunctionType overrideFunc)
{
    yield return ResultSense.FalseDominates;

    if (prototypeFunc.ReturnType != overrideFunc.ReturnType)
    {
        if (prototypeFunc.ReturnType is InheritableType protoInhType
            && overrideFunc.ReturnType is InheritableType overrideInhType
            && overrideInhType.IsDescendantOf(protoInhType))
        {
            yield return Result.True;
        }
        else
        {
            yield return Result.False;
            yield return new OverrideFunctionReturnTypeMismatchError(prototypeFunc, overrideFunc, overrideFunc.DefiningToken);
        }
    }
    if (prototypeFunc.ParameterListDiffers(overrideFunc))
    {
        yield return Result.False;
        yield return new OverrideFunctionParameterListMismatchError(prototypeFunc, overrideFunc, overrideFunc.DefiningToken);
    }
}
```

## How to handle results and errors

Extension methods for result processing can be found in `ResultExtensions.cs`.