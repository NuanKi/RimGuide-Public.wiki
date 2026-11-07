# Context Hooks

Use a context hook when the drawing method receives a subject you want to expose to the article. This example attaches help to the row rectangle and passes the selected building Def.

| Field | Meaning |
| --- | --- |
| `method` | Required `Namespace.Type:Method`. |
| `source` | Parameter name or zero-based index. Omit to use the instance. |
| `target` | Member path from the source. Omit to use the source itself. A missing member value also falls back to the source. |
| `rect` | Optional Rect parameter to register as a clickable region. |
| `offset` | Optional `x,y,width,height` subregion. Supply positive width and height; context offsets use the dimensions as written. |
| `control` | Binding ID for the optional region. |

## Example

This example assumes the fictional mod `example.mymod` declares `void DrawRow(Rect rect, ThingDef building)` on `Example.Settings`. See the [test fixture](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks#try-the-four-examples) or adapt the names to the actual target mod. Use this as a standalone XML file loaded when RimGuide and the target mod are active.

```xml
<Defs>
  <RimGuide.GuideHookDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_building_Hook</defName>
    <targetPackage>example.mymod</targetPackage>
    <surface>Settings</surface>
    <contexts><li>
      <method>Example.Settings:DrawRow</method><source>building</source>
      <rect>rect</rect><control>building</control>
    </li></contexts>
  </RimGuide.GuideHookDef>
  <RimGuide.GuideArticleDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_building_Help</defName>
    <label>Context Hooks example</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <body><![CDATA[# Context Hooks example

<Value name="label" fallback="No building selected" />
]]></body>
  </RimGuide.GuideArticleDef>
  <RimGuide.GuideBindingDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_building_Binding</defName>
    <targetPackage>example.mymod</targetPackage><surface>Settings</surface>
    <control>building</control><article>Example_building_Help</article><kind>Explicit</kind>
  </RimGuide.GuideBindingDef>
</Defs>
```

## Verify in game

The article displays the selected building’s label. Hover or Ctrl-click inside the row. If the hook fails, check the game log for `[RimGuide] Hook:` diagnostics and verify the target mod’s actual method signature.

[XML Hooks overview](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks)
