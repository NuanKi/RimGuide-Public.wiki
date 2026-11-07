# XML Hooks

Use an XML hook to attach help to an existing drawing method when you cannot add C# wrappers to that UI. The hook identifies what was drawn. A guide binding connects that identity to the article.

| Hook | Use it when |
| --- | --- |
| [Context](https://github.com/NuanKi/RimGuide-Public/wiki/Context-Hooks) | You need to pass the object being drawn, such as a selected Def. |
| [Control](https://github.com/NuanKi/RimGuide-Public/wiki/Control-Hooks) | A drawing method corresponds to a particular control. |
| [Text matching](https://github.com/NuanKi/RimGuide-Public/wiki/Text-Matching) | A shared method draws multiple controls distinguished by their labels. |
| [Region](https://github.com/NuanKi/RimGuide-Public/wiki/Region-Hooks) | Only a specific rectangle should open help. |

## Common fields

Set `targetPackage` to the active mod being hooked and use the exact same `surface` as the binding. A method name uses `Namespace.Type:Method`. RimGuide looks for eligible overloads. Parameter names are exact, and numeric selectors start at zero. `targetLabelControl` can supply an ID for a recognized context label when no text mapping matches.

Use `MayRequire` or conditional load folders so RimWorld only loads RimGuide Def types when the framework is present. The inherited `requiredPackages` filter is evaluated by RimGuide after those Defs have loaded.

## Try the four examples

The four pages use the following target methods. If you want to try the examples unchanged, compile this class in your test mod, set that mod’s package ID to `example.mymod`, and call the relevant method from your settings window. Pass the class an ordinary reset callback. For the row examples, supply a building Def. Test **one XML example at a time**, since the context and region examples both hook `DrawRow`.

```csharp
using System;
using System.Runtime.CompilerServices;
using UnityEngine;
using Verse;

namespace Example;

internal sealed class Settings
{
    private readonly Action reset;

    internal Settings(Action reset) => this.reset = reset;

    [MethodImpl(MethodImplOptions.NoInlining)]
    internal void DrawReset(Rect rect)
    {
        if (Widgets.ButtonText(rect, "Reset")) reset();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    internal void DrawRow(Rect rect, ThingDef building) =>
        Widgets.Label(rect, building.LabelCap);

    [MethodImpl(MethodImplOptions.NoInlining)]
    internal void DrawOption(Rect rect, string label) =>
        Widgets.Label(rect, label);
}
```

For an actual integration, check the target mod’s compiled method names and parameters. Use the game log to diagnose `[RimGuide] Hook:` warnings after startup. C# [lifecycle hooks](https://github.com/NuanKi/RimGuide-Public/wiki/Lifecycle-and-Troubleshooting) serve a different purpose: observing reader events.
