# Assets

For the in-game picker and import controls, see the [Studio asset browser](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Editor-Reference#asset-browser).

For a texture at `Textures/Guide/Solar.png`, use `Guide/Solar` as the logical path. Use a Def icon when the picture should follow the selected Def's icon.

```xml
<Image package="example.mymod" path="Guide/Solar" mode="source" alt="Solar panel" />
<DefIcon type="ThingDef" def="SolarGenerator" />
```

`mode="source"` requests the named package's asset first. `mode="game"` uses the game content lookup and follows applicable overrides. Use the guide author's asset browser to pick installed textures and Def icons. Supply an `alt` label for an unavailable image.

## Register a custom asset source

```csharp
using System.Collections.Generic;
using RimGuide;
using UnityEngine;

internal sealed class ExampleAssets : IGuideAssetSource
{
    private readonly Texture2D solarTexture;

    public ExampleAssets(Texture2D solarTexture) => this.solarTexture = solarTexture;
    public string Id => "example.mymod.assets";

    public IEnumerable<GuideAsset> Enumerate()
    {
        yield return new GuideAsset("solar", "Solar panel", "example.mymod",
            "Guide/Solar", AlreadyLoaded: true);
    }

    public bool TryLoad(string assetId, out Texture2D? texture)
    {
        texture = assetId == "solar" ? solarTexture : null;
        return texture != null;
    }
}
```

Call `GuideApi.RegisterAssetSource(new ExampleAssets(texture))` once, after your mod has loaded the texture. Use the registered source ID and asset ID in the guide.

```xml
<Image package="example.mymod" path="Guide/Solar" source="example.mymod.assets" asset="solar" alt="Solar panel" />
```

Open the article after registration to check that it draws your supplied texture. With the source absent, the image uses its `alt` text. Keep the supplied texture alive while the guide uses it. Register before the first lookup because the reader can cache misses. For lookup and registration contracts, see [Asset sources](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#asset-sources).
