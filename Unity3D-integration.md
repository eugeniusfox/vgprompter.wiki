**Work in progress!**

For now, here's the dump of the script I'm finalizing for my Unity3D plugin demo.

See [[Running the script]] for more details on the approach; in Unity3D, the delegates required by the equivalent of Run methods are coroutines (`IEnumerator<TResult>` methods).

```csharp
public class ScriptManager : MonoBehaviour {

    static readonly Color Green = new Color(0.573607f, 0.7647059f, 0.2698962f);

    public string script_path;
    public GameObject TheCube, Textbox;
    public float LineDelay = 2;

    Text textbox;
    TheCube cube;
    Script script;

    void Start() {

        cube = TheCube.GetComponent<TheCube>();
        textbox = Textbox.GetComponent<Text>();

        Script.Parser.Logger = new VGPrompter.Logger("Parser", Debug.Log);

        Debug.Log(script_path);
        script = Script.FromSource(script_path);
        script.Logger = new VGPrompter.Logger("Debug", Debug.Log);

        var actions = new Dictionary<string, Action>() {
            { "DoNothing", () => { } },
            { "TurnCubeGreen", () => ChangeCubeColor(Green) },
            { "TurnCubeBlue", () => ChangeCubeColor(Color.blue) }
        };

        var conditions = new Dictionary<string, Func<bool>>() {
            { "True", () => true },
            { "False", () => false },
            { "CurrentColorNotGreen", () => cube.CurrentColor != Green }
        };

        script.SetDelegates(conditions, actions);

        script.Prime();
        script.Validate();

        StartCoroutine(script.GetCurrentEnumerator(OnLine, SelectChoice, OnChoiceSelected, OnReturn));
    }


    /* Coroutines required by the plugin */
    
    IEnumerator OnReturn() {

        // Show a last message when the script ends

        textbox.text = "The End";
        yield return new WaitForSecondsRealtime(2f);
        cube.GetComponent<Rigidbody>().useGravity = true;
        yield return new WaitForSecondsRealtime(5f);
        TheCube.SetActive(false);
        yield return null;
    }

    IEnumerator OnChoiceSelected(Script.MenuWrapper menu, Script.ChoiceWrapper choice) {

        // Show the choice text after the choice has been selected

        textbox.text = choice.ToString();
        yield return new WaitForSecondsRealtime(2f);
    }

    IEnumerator<int?> SelectChoice(Script.MenuWrapper menu) {

        // Show the menu and return the choice index once selected

        int n = 0;

        textbox.text = string.Join("\n",
            menu.TrueChoices
                .Select((x, i) => string.Format("[{0}] {1}", i, x.Text))
                .ToArray());

        while (!(DigitWasPressed(ref n) && n >= 0 && n < menu.TrueCount))
            yield return null;

        yield return menu.TrueChoices[n].Index;
    }

    IEnumerator OnLine(Script.LineWrapper line) {

        // Show the dialogue line

        var dline = line as Script.LineWrapper;
        textbox.text = dline.Text;
        yield return new WaitForSecondsRealtime(LineDelay);
    }
}
```