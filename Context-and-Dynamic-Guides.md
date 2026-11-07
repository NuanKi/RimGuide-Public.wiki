# Context and Dynamic Guides

Pass the selected item into the reader and build a sidebar from Defs.

## Pass a selected item

Inside the correct guide scope, pass the subject as `target` and any explicit strings as values. The example assumes `buildingDef` is the selected `ThingDef`.

```csharp
var context = new GuideContext(target: buildingDef).WithValue("profile", "Default");
GuideApi.Label(rect, "Building settings", "Building", context);
```

Give `Building` a [binding](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings) and put this in its article body.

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

## Build a sidebar from your own catalog

**ASGS uses this pattern.** Its integration registers `ASGS_Storage` from its storage catalog. Its guide uses `folder-defs:ASGS_Storage` for the sidebar and `<DefCard type="ASGS_Storage" def="*" />` for the list of supported storage. The catalog decides which buildings are eligible. The name is a collection key, not a new Def class.

The example below uses `Example_Buildings` for your own list. Pass a callback that returns your current eligible building Defs. Call the refresh method after changing that catalog.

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

To check the example, register a list with two known building Defs and open your guide. Expand **Buildings** and select each entry to check its name and description. Remove one Def from the backing list and call `CatalogChanged()`. The sidebar should reflect the updated list.

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference)
