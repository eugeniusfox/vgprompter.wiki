The script can be loaded both from source and a binary serialization; before it can be run it must be initialized by providing the delegate methods referenced in the source and then calling the `Prime` method.

#From source
The script can be loaded either from a single .rpy files or a folder containing .rpy files (the search can be recursive).

```csharp
var script_from_file = Script.FromSource(@"path/to/script.rpy");
var script_from_dir = Script.FromSource(@"path/to/scripts", recursive: true);
```

The `FromSource` method has an optional `ignore_unsupported_renpy` argument (defaulting to `false`) that forces the parser to ignore unsupported Ren'Py statements instead of throwing an error; this is meant to ease the porting of the script from Ren'Py, but it has some limitations; e.g., it would fail in case of:
- Ren'Py statements split over multiple lines;
- conditions that are not simple references to a variable.

Compatibility with Ren'Py is not really the goal, anyway.

#From binary
The Script object can be serialized via the `ToBinary` method. To load it from a file containing the binary serialization of the object:

```csharp
var script_from_binary = Script.FromBinary(@"path/to/script.bin")
```

See [[Script serialization]] for further information.

#Embedding the logic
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

The Script object exposes the dictionaries via the `Conditions` and `Actions` public properties.