# Controls and XML Bindings

Give a control a stable identity and connect it to a guide article.

## Bind a control to an article

The direct-reference equivalent of the optional bridge uses the same identifiers. Call this method during normal UI drawing and handle its return value as you would a native button.

<!-- example: direct-control -->
```csharp
using RimGuide;
using UnityEngine;

internal static class SettingsHelp
{
    internal static bool DrawReset(Rect rect)
    {
        using var scope = GuideApi.BeginScope("example.mymod", "Settings");
        return GuideApi.Button(rect, "Reset", "Reset");
    }
}
```

<!-- example: control-defs -->
```xml
<Defs>
  <RimGuide.GuideArticleDef>
    <defName>Example_ResetHelp</defName>
    <label>Reset settings</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <body><![CDATA[# Reset settings

## What changes

Reset restores this mod's settings to their defaults.
]]></body>
  </RimGuide.GuideArticleDef>
  <RimGuide.GuideBindingDef>
    <defName>Example_ResetBinding</defName>
    <targetPackage>example.mymod</targetPackage>
    <surface>Settings</surface>
    <control>Reset</control>
    <article>Example_ResetHelp</article>
    <anchor>what-changes</anchor>
    <kind>Explicit</kind>
    <priority>0</priority>
  </RimGuide.GuideBindingDef>
</Defs>
```

- The package ID matches without regard to case. Surface and control IDs must match exactly. Keep them stable and independent of translated labels.
- The binding's article must be available in the target mod's scope. Multiple matches sort by binding kind (`Explicit`, `Semantic`, `Captured`), then higher priority, later source load order, and ordinal binding ID. Duplicate article-and-anchor destinations collapse. The first match opens.
- Omit `anchor` to open at the start. The example heading produces `what-changes`. Set targetPackages on the book to scope its articles to a mod, or set it on an article to override the book targets.
- An unmatched control continues to behave normally. For a custom widget, call `Handle` first, draw the widget on every normal UI pass, and call `DrawHint` afterward in the same scope. Gate the widget's action on `!owned`, or preserve its previous edited value if the help gesture owns input. Skipping the draw can make controls disappear during repaint.

### Open help directly

```csharp
bool opened = GuideApi.Open("Example_ResetHelp", "what-changes");
```

Use direct opening when a control is explicitly a help button. A return value of `true` does not guarantee that the anchor was reached. See the [control wrappers and signatures](https://github.com/NuanKi/RimGuide-Public/blob/main/docs/api-reference.md#opening-guides-and-drawing-controls).

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/blob/main/docs/api-reference.md)
