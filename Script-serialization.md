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