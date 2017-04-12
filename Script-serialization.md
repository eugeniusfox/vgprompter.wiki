### Release 0.9.*-beta
Release 0.9.0-beta introduces one breaking change: now the strings of the script are serialized and stored in a separate CSV file, and therefore to de/serialize everything at once I introduced the 'ToFiles' and 'FromFiles' methods:

```csharp
var fp_script = "path/to/script.bin";
var fp_strings = "path/to/strings.csv";

Script script;
// ...

// Serialize
script.ToFiles(fp_script, fp_strings);

// Deserialize
var same_script = Script.FromFiles(fp_script, fp_strings);
```

If you want to de/serialize the strings independently of the control flow, you can use the following methods instead:

```csharp
// Serialize
script.SaveStrings(fp_strings);
script.ToBinary(fp_script);

// Deserialize
var same_script = Script.FromBinary(fp_script);
same_script.LoadStrings(fp_strings);
```

### Release 0.8.*-beta

The Script object can be serialized via the `ToBinary` method, and deserialized back via the `Script.FromBinary` static method.

The execution of the script can be resumed from either the last line evaluated or the following one by setting the `RepeatLastLineOnRecover` flag accordingly and then calling the `RunFromCurrentLine` method (which falls back to `RunFromBeginning` if the script was never run or its state was reset).

```csharp
// A contrived way of interrupting the execution of the script (at line 3)
var i = 0;
foreach (var line in script1) {
    if (i++ > 2) {
        break;
    }
}

// Serialize script
var bytes = script1.ToBinary();

// Deserialize script
var script2 = Script.FromBinary(bytes);

// Resume execution from line 3
script2.RepeatLastLineOnRecover = true;
script2.RunFromCurrentLine(
    OnMenu: menu => 0,
    OnLine: line => Console.WriteLine(line.ToString()));
```