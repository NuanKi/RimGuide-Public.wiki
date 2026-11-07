# Context and Dynamic Guides

Pass the selected item into the reader and build a sidebar from Defs.

## Context and dynamic articles

[`GuideContext` and `GuideIdentity`](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideApi.cs) carry the data and identity used to open contextual help. The wrappers build the identity from the current scope and the control ID.

```csharp
readonly record struct GuideIdentity(string PackageId, string SurfaceId, string ControlId);

GuideContext(
    IReadOnlyDictionary<string, string>? values = null,
    object? target = null,
    object? source = null,
    IReadOnlyDictionary<string, object>? customObjects = null)
```

| Member | Behavior |
| --- | --- |
| `IReadOnlyDictionary<string, string> Values { get; }` | A copy of the input string values. Lookups use case-sensitive keys. |
| `bool TryGetTarget(out object? value)` / `bool TryGetTarget<T>(out T? value) where T : class` | Read the weakly held subject, commonly a Def. The generic form also checks its type. |
| `bool TryGetSource(out object? value)` / `bool TryGetSource<T>(out T? value) where T : class` | Read the weakly held host object, for example the settings row. |
| `bool TryGetObject(string key, out object? value)` / `bool TryGetObject<T>(string key, out T? value) where T : class` | Read a named weak reference using a case-insensitive key. |
| `GuideContext WithTarget(object newTarget)` / `GuideContext WithSource(object newSource)` | Return a new context with the given object replaced. |
| `GuideContext WithObject(string key, object customObject)` / `GuideContext WithValue(string key, string value)` | Return a new context with an entry added or replaced. |

Object lookups return `false` if the reference is missing, collected, or of the wrong requested type. Keep long-lived objects alive in the owning mod or pass string snapshots when the data must survive. The `With…` methods carry forward values and other objects still alive at the time of the call.

For example, pass `new GuideContext(values: new Dictionary<string, string> { ["profile"] = "Default" }, target: buildingDef)` as the last argument to a wrapper. A corresponding article can use this markup.

<!-- example: context-markup -->
```xml
<Value name="profile" fallback="No profile selected" />
<If name="has-target">
  <Value name="label" fallback="Unnamed building" />
  <Value name="description" fallback="Description unavailable" />
</If>
<Unless name="has-target">
  Select a building to see its details.
</Unless>
```

For a dynamic sidebar, register a named Def collection once. This example uses a building collection supplied by the host mod.

<!-- example: dynamic-source -->
```csharp
using System;
using System.Collections.Generic;
using RimGuide;
using Verse;

internal static class BuildingGuide
{
    internal static void Register(Func<IEnumerable<Def>> currentBuildings) =>
        GuideApi.RegisterDefSource("Example_Buildings", currentBuildings);

    internal static void CatalogChanged() => GuideApi.InvalidateContent();
}
```

<!-- example: dynamic-defs -->
```xml
<Defs>
  <RimGuide.GuideArticleDef>
    <defName>Example_BuildingHelp</defName>
    <label>Buildings</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <tags><li>folder-defs:Example_Buildings</li></tags>
    <body><![CDATA[# <Value name="label" fallback="Select a building" />

<Value name="description" fallback="Choose a building in the sidebar." />
]]></body>
  </RimGuide.GuideArticleDef>
</Defs>
```

Use the `folder-defs:` tag to populate the sidebar and the dynamic first heading to use the article as an item template. The selected Def becomes the context target. If a Def-specific article named `Example_BuildingHelp_<defName>` exists, the contextual open can resolve to that article instead. Call `InvalidateContent()` after changing the backing collection or live data. Keep the collection callback fast and bounded.



[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/blob/main/docs/api-reference.md)
