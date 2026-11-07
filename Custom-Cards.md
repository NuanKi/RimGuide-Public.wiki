# Custom Cards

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

[API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#card-drawers)
