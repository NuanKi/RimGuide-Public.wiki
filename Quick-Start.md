# Quick Start

Choose the approach that fits your mod:

| Situation | Start here |
| --- | --- |
| You only want to write a guide | [Studio Quick Start](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Quick-Start) or [Guide XML and Markup](https://github.com/NuanKi/RimGuide-Public/wiki/Guide-Authoring). No C# reference is needed. |
| You own the UI and want optional RimGuide support | Use the example below. |
| Your mod already requires RimGuide | Use [the direct C# wrapper](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings). |
| You want to attach help to another mod’s existing UI | See [XML Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks). |

## Draw one button with optional help

Add this class to your mod and call `OptionalRimGuide.DrawReset(rect)` from your settings window. Run your existing reset action only when it returns `true`. Your mod still draws the usual button when RimGuide or the required API methods are absent.

```csharp
using System;
using System.Reflection;
using UnityEngine;
using Verse;

internal static class OptionalRimGuide
{
    private static readonly Lazy<(MethodInfo Scope, MethodInfo Button)?> Api =
        new(() => ModsConfig.IsActive("nuanki.rimguide")
            ? Bind(GenTypes.GetTypeInAnyAssembly("RimGuide.GuideApi"),
                   GenTypes.GetTypeInAnyAssembly("RimGuide.GuideContext"))
            : null);

    private static (MethodInfo, MethodInfo)? Bind(Type? api, Type? context)
    {
        if (api == null || context == null) return null;

        const BindingFlags flags = BindingFlags.Public | BindingFlags.Static;
        var scope = api.GetMethod("BeginScope", flags, new[] { typeof(string), typeof(string) });
        var button = api.GetMethod("Button", flags,
            new[] { typeof(Rect), typeof(string), typeof(string), context });

        return scope?.ReturnType == typeof(IDisposable) && button?.ReturnType == typeof(bool)
            ? (scope, button)
            : null;
    }

    internal static bool DrawReset(Rect rect)
    {
        if (Api.Value is not { } api)
            return Widgets.ButtonText(rect, "Reset");

        using var scope = (IDisposable?)api.Scope.Invoke(null, new object[] { "example.mymod", "Settings" });
        return api.Button.Invoke(null, new object?[] { rect, "Reset", "Reset", null }) is true;
    }
}
```

The bridge looks up two methods once. `BeginScope` identifies your mod and screen. `Button` draws the native button and handles help input and the hint. Replace `example.mymod` with your package ID and use the same package, surface, and control in [the matching XML](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings). The two `"Reset"` arguments are the displayed label and the stable control ID. Only the label should be translated.

## Load the guide only when RimGuide is active

Put the example XML in `1.7/Mods/RimGuide/Defs/Guide.xml`. Merge this entry into the existing `v1.7` list in your mod’s `LoadFolders.xml`, keeping its normal folders. If you don’t have a load-folders file, see the [complete 1.7 example](https://github.com/NuanKi/RimGuide-Public/wiki/Ship-a-Guide-with-Your-Mod#embed-an-optional-guide).

```xml
<li IfModActive="nuanki.rimguide">1.7/Mods/RimGuide</li>
```

The host mod compiles against RimWorld and Unity. Leave RimGuide types out of its compiled signatures and initializers. Players get RimGuide’s assemblies from their RimGuide installation.

## Check it in RimWorld

1. Enable Harmony, RimGuide, and your mod. In your settings window, Ctrl-click **Reset**. The guide should open at **What changes**, and the reset action should stay untouched.
2. Click **Reset** normally. The reset should run.
3. Disable RimGuide and restart. The mod should still load, and the button should work normally.

For a custom control whose drawing you need to preserve, see [Custom widgets](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings#custom-widgets).
