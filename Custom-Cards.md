# Custom Cards

Use a custom card when a guide needs its own drawing code. The drawer reports its height and paints inside the space RimGuide allocates.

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

Preview the article after registration. It should show **Solar output information**. The parser can still report an unknown-tag warning because registration adds a renderer, and the reader looks up the drawer by tag name. Text drawn directly in the card is outside the reader’s built-in article search. See [drawer signatures and registration](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#card-drawers).
