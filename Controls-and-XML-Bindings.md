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
- Set the documented package on the article or book if the guide should appear under another mod. A mismatched documented package can prevent the control from finding the article even if all three binding IDs are correct.
- Omit `anchor` to open at the start. The example heading produces `what-changes`. Set targetPackages on the book to scope its articles to a mod, or set it on an article to override the book targets.
- An unmatched control continues to behave normally.

### Custom widgets

Use the wrappers for standard controls. If you draw your own control, keep its drawing code and call RimGuide around it:

```csharp
using var scope = GuideApi.BeginScope("example.mymod", "Settings");
bool owned = GuideApi.Handle(rect, "Reset");
bool clicked = DrawMyResetButton(rect); // Your existing drawing method.
GuideApi.DrawHint(rect, "Reset");
if (clicked && !owned)
    ResetSettings();
```

Always draw the widget, even when `Handle` returns `true` on repaint. Gate its action, or keep the previous value for an editable control. For optional support, resolve `Handle(Rect, string, GuideContext)` and `DrawHint(Rect, string)` by reflection instead of referencing RimGuide from the host assembly.

### Open help directly

```csharp
bool opened = GuideApi.Open("Example_ResetHelp", "what-changes");
```

Use direct opening when a control is explicitly a help button. A return value of `true` does not guarantee that the anchor was reached. See the [control wrappers and signatures](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#opening-guides-and-drawing-controls).

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference)
