Any condition or reference in the Script must be bound to an appropriate delegate function before the Script can be run at all. The aliases are collected in two dictionaries, which are checked when compiling the Script, so that typos result in exceptions as soon as the Script goes through validation.

You are free to feed the Script your logic as separate dictionaries linking aliases to `Action` and `Func<bool>` functions respectively.

```csharp
var actions = new Dictionary<string, Action>() {
    { "DoNothing", () => { } }
}

var conditions = new Dictionary<string, Func<bool>>() {
    { "True", () => true },
    { "False", () => false }
};

script.SetDelegates(conditions, actions);
script.Prime();
```

The Script object exposes the dictionaries as the `Conditions` and `Actions` public properties, respectively.