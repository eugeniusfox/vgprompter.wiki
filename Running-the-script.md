The Script object can either be iterated over manually, to allow for the maximum degree of customization, or by feeding it two functions to handle dialogue lines and menus respectively (a third optional function allows to handle references).

The Script object or a given `label` block can also be iterated over via coroutines; since this is the way to go in Unity3D, my focus is currently on such methods. See the [[Unity3D-specific documentation|Unity3D integration]].

# Script Run methods
`OnMenu` must return an integer (representing the index of the choice to be selected). If no `OnReference` delegate is provided, the action bound to the reference still gets executed.

```csharp
script.RunFromBeginning(
    OnMenu: menu => (new Random()).Next(menu.Count - 1),
    OnLine: line => Console.WriteLine(line.ToString()),
    OnReference: reference => reference.Action());
```

The `RunFromCurrentLine` method allows to start from the last saved state.

The optional argument `Take` allows to limit the number of lines to be executed *a priori*. It's there for testing purposes.

# Script as enumerable
If you insist on micromanaging... Keep in mind that if a Menu line is encountered, the CurrentChoiceIndex property must be set to a valid index before the following iteration.

```csharp
script.Prime();  // Bad things would happen otherwise

foreach (var x in script) {

    if (x is Script.MenuWrapper) {

        var menu = x as Script.MenuWrapper;
        var i = (new Random()).Next(menu.Count - 1);
        script.CurrentChoiceIndex = (uint)i;

    } else if (x is Script.LineWrapper) {

        var line = x as Script.LineWrapper;
        Console.WriteLine(line.ToString());

    } else if (x is Script.ReferenceWrapper) {

        var reference = x as Script.ReferenceWrapper;
        switch (reference.Tag) {
            case "DoNothing":
                Console.WriteLine("Why bother?");
                break;
            case default:
                reference.Action();
                break;
        }

    }
}
```