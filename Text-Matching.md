# Text Matching

Use text matching when a drawing method serves multiple controls. Give the text parameter name and map each relevant label to a distinct control ID.

| Field | Meaning |
| --- | --- |
| `key` | Translation key whose current translation is matched exactly. |
| `text` | Literal exact match. |
| `contains` | Case-insensitive substring. Exact matches take precedence. Among substring matches, the first configured entry wins. |
| `control` | Binding ID returned for the matched label. |

## Example

This example assumes the fictional mod `example.mymod` declares `void DrawOption(Rect rect, string label)` on `Example.Settings`. See the [test fixture](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks#try-the-four-examples) or adapt the names to the actual target mod. Use this as a standalone XML file loaded when RimGuide and the target mod are active.

```xml
<Defs>
  <RimGuide.GuideHookDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_power_Hook</defName>
    <targetPackage>example.mymod</targetPackage>
    <surface>Settings</surface>
    <controls><li>
      <method>Example.Settings:DrawOption</method><text>label</text>
    </li></controls>
    <texts>
      <li><key>Example_Power</key><control>power</control></li>
      <li><text>Power</text><control>power</control></li>
      <li><contains>Power output</contains><control>power</control></li>
    </texts>
  </RimGuide.GuideHookDef>
  <RimGuide.GuideArticleDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_power_Help</defName>
    <label>Text Matching example</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <body><![CDATA[# Text Matching example

This guide describes the selected control.
]]></body>
  </RimGuide.GuideArticleDef>
  <RimGuide.GuideBindingDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_power_Binding</defName>
    <targetPackage>example.mymod</targetPackage><surface>Settings</surface>
    <control>power</control><article>Example_power_Help</article><kind>Explicit</kind>
  </RimGuide.GuideBindingDef>
</Defs>
```

## Verify in game

Call `DrawOption` with `"Power"`, `"Power output: 80 W"`, and an unrelated label. To test the translation-key rule, add `<Example_Power>Power</Example_Power>` in your mod’s keyed translations and pass `"Example_Power".Translate().ToString()` as the label. Change the translation to distinguish that rule from the literal match. Confirm unrelated labels do not open this topic. If the hook fails, check the game log for `[RimGuide] Hook:` diagnostics and verify the target mod’s actual method signature.

[XML Hooks overview](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks)
