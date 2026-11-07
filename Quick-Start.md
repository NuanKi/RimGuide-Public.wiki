# Quick Start

Set up optional support and test your first Ctrl-click.

## Optional integration

Use this approach if your mod should load and work without RimGuide. The host mod references RimWorld and Unity only. It discovers RimGuide by name after startup, when the settings control first draws. The bridge caches the exact signatures it needs and falls back to the same native button if RimGuide is missing, inactive, or incompatible.

<!-- example: optional-bridge -->
```csharp
using System;
using System.Reflection;
using UnityEngine;
using Verse;

internal static class OptionalRimGuide
{
    private sealed record Api(MethodInfo BeginScope, MethodInfo Handle, MethodInfo DrawHint);
    private static readonly Lazy<Api?> ApiMethods = new(FindApi);

    private static Api? FindApi()
    {
        if (!ModsConfig.IsActive("nuanki.rimguide"))
            return null;

        return Resolve(GenTypes.GetTypeInAnyAssembly("RimGuide.GuideApi"),
            GenTypes.GetTypeInAnyAssembly("RimGuide.GuideContext"));
    }

    // Keeping discovery separate also lets this contract be checked offline.
    internal static bool Supports(Type? api, Type? context) => Resolve(api, context) != null;

    private static Api? Resolve(Type? api, Type? context)
    {
        var version = api?.GetField("ApiVersion", BindingFlags.Public | BindingFlags.Static);
        if (api == null || context == null || version is not { IsLiteral: true } ||
            version.GetRawConstantValue() is not 1)
            return null;

        const BindingFlags flags = BindingFlags.Public | BindingFlags.Static;
        MethodInfo? scope = api.GetMethod("BeginScope", flags, new[] { typeof(string), typeof(string) });
        MethodInfo? handle = api.GetMethod("Handle", flags, new[] { typeof(Rect), typeof(string), context });
        MethodInfo? hint = api.GetMethod("DrawHint", flags, new[] { typeof(Rect), typeof(string) });

        return scope?.ReturnType == typeof(IDisposable) && handle?.ReturnType == typeof(bool) &&
            hint?.ReturnType == typeof(void)
            ? new Api(scope, handle, hint)
            : null;
    }

    internal static bool DrawReset(Rect rect)
    {
        var api = ApiMethods.Value;
        if (api == null)
            return Widgets.ButtonText(rect, "Reset");

        using var scope = (IDisposable?)api.BeginScope.Invoke(null, new object[] { "example.mymod", "Settings" });
        bool owned = api.Handle.Invoke(null, new object?[] { rect, "Reset", null }) is true;
        bool clicked = Widgets.ButtonText(rect, "Reset");
        api.DrawHint.Invoke(null, new object[] { rect, "Reset" });
        return clicked && !owned;
    }
}
```

Call `OptionalRimGuide.DrawReset(rect)` in your normal window drawing code and run the reset only if it returns `true`. The compatibility check covers discovery and signatures. The example lets errors during invocation surface for debugging. Keep RimGuide types out of the host mod's compiled signatures, fields, and initializers. Checking `GuideApi.Available` requires the API assembly to already be loadable.

Put the guide below `1.7/Mods/RimGuide/Defs/Guide.xml`. Merge this pattern into your mod's existing `LoadFolders.xml`, preserving its other entries.

<!-- example: conditional-folders -->
```xml
<loadFolders>
  <v1.7>
    <li>1.7</li>
    <li IfModActive="nuanki.rimguide">1.7/Mods/RimGuide</li>
  </v1.7>
</loadFolders>
```

If RimGuide is a **required** dependency of your mod, you can instead declare `nuanki.rimguide` as a mod dependency and reference its `RimGuide.Api.dll` at build time with copy-local disabled. Keep RimGuide and its assemblies in the separate RimGuide installation in either setup. See the [license](https://github.com/NuanKi/RimGuide-Public/blob/main/LICENSE).

### Try it in game

1. Enable Harmony, RimGuide, and your mod. Open your settings window.
2. Ctrl-click **Reset**. The guide should open at **What changes** and your settings should stay intact.
3. Close the guide and click **Reset** normally. Then repeat with RimGuide disabled to verify your optional integration still loads and the ordinary button works.

Use the matching [article and binding XML](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings).

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/blob/main/docs/api-reference.md)
