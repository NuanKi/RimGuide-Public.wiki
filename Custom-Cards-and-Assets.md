# Custom Cards and Assets

Draw custom guide widgets and supply images.

## Custom cards and assets

### Card drawers

```csharp
interface IGuideCardDrawer
{
    string TagName { get; }
    float Measure(float width, IReadOnlyDictionary<string, string> attributes, GuideContext? context);
    void Draw(Rect rect, IReadOnlyDictionary<string, string> attributes,
        GuideContext? context, Action<string> navigate);
}
```

For a registered custom block such as `<ExampleSolarCard />`, `Measure` supplies its height for the available width and `Draw` paints within the allocated rectangle. The renderer can cache measurement and skip offscreen drawing. Use the navigation callback for links such as `guide:Example_ResetHelp#what-changes`. Text painted directly by a custom drawer is outside the reader's built-in text search.

- `void RegisterCardDrawer(IGuideCardDrawer drawer)` adds or replaces a drawer by case-insensitive tag name and invalidates content. Use a distinctive name that avoids built-in tags.
- `bool UnregisterCardDrawer(string tagName)` removes the drawer and invalidates on success. `bool TryCardDrawer(string tagName, out IGuideCardDrawer drawer)` looks up a tag.

### Asset sources

See [asset declarations](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideAssets.cs).

```csharp
sealed record GuideAsset(
    string Id, string Label, string PackageId, string LogicalPath,
    string Kind = "Texture", string DefType = "", string DefName = "",
    string SourceId = "", bool AlreadyLoaded = false);

interface IGuideAssetSource
{
    string Id { get; }
    IEnumerable<GuideAsset> Enumerate();
    bool TryLoad(string assetId, out Texture2D? texture);
}
```

The record's positional properties describe an asset ID, display label, owner package, logical path, kind, optional Def identity, source, and loaded state. Supply stable IDs and metadata from `Enumerate()`. The authoring catalog stamps the source ID when it rebuilds. `TryLoad` receives the asset ID and should provide a texture on success or null on failure. The runtime can cache loaded textures and misses, so use stable assets and register before they are first requested.

```xml
<Image package="example.mymod" path="Guide/Solar" source="example.mymod.assets" asset="solar" alt="Solar panel" />
```

- `void RegisterAssetSource(IGuideAssetSource source)` adds a source by case-sensitive ID. A duplicate throws `InvalidOperationException`. Registration does not invalidate content or rebuild the catalog, and there is no public removal method.
- `bool TryAssetSource(string id, out IGuideAssetSource source)` looks up an exact source ID.
- `IReadOnlyCollection<IGuideAssetSource> AssetSources { get; }` exposes the live values collection. Avoid enumerating while sources are being registered.

### Example: a custom card

```csharp
using System;
using System.Collections.Generic;
using RimGuide;
using UnityEngine;
using Verse;

internal sealed class ExampleSolarCard : IGuideCardDrawer
{
    public string TagName => "ExampleSolarCard";

    public float Measure(float width, IReadOnlyDictionary<string, string> attributes,
        GuideContext? context) => 30f;

    public void Draw(Rect rect, IReadOnlyDictionary<string, string> attributes,
        GuideContext? context, Action<string> navigate)
    {
        Widgets.Label(rect, "Solar output information");
    }
}
```

Register `new ExampleSolarCard()` with `GuideApi.RegisterCardDrawer` during initialization, then add `<ExampleSolarCard />` on its own line in the article body.

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/blob/main/docs/api-reference.md)
