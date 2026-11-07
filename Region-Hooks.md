# Region Hooks

Use a region hook when you want a particular area of a drawn row to open help. This example makes only a 32-by-32 square at the top left of the row clickable.

| Field | Meaning |
| --- | --- |
| `method` | Required `Namespace.Type:Method` with a Rect parameter. |
| `rect` | Rect argument name/index. Defaults to the first Rect argument. |
| `offset` | `x,y,width,height` relative to that Rect. Zero or negative dimensions use the corresponding base dimension plus the supplied value minus the axis offset. |
| `source` | Parameter name/index. Defaults to the instance. |
| `package` | Comma-separated package member paths. First nonempty value wins. If all paths are empty or unresolved, the hook target package is used. |
| `control` | Fixed binding ID. |
| `controlFrom` | Comma-separated paths tried when `control` is empty. |
| `label` | Member path exposed as the explicit `label` value. |
| `target` | Member path to the subject. Defaults to the source. |
| `fallback` | `book` permits the first matching book’s landing article if no control binding exists. |

## Example

This example assumes the fictional mod `example.mymod` declares `void DrawRow(Rect rect, ThingDef building)` on `Example.Settings`. See the [test fixture](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks#try-the-four-examples) or adapt the names to the actual target mod. Use this as a standalone XML file loaded when RimGuide and the target mod are active.

```xml
<Defs>
  <RimGuide.GuideHookDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_icon_Hook</defName>
    <targetPackage>example.mymod</targetPackage>
    <surface>Settings</surface>
    <regions><li>
      <method>Example.Settings:DrawRow</method><rect>rect</rect>
      <source>building</source><offset>0,0,32,32</offset><control>icon</control>
    </li></regions>
  </RimGuide.GuideHookDef>
  <RimGuide.GuideArticleDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_icon_Help</defName>
    <label>Region Hooks example</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <body><![CDATA[# Region Hooks example

<Value name="label" fallback="No building selected" />
]]></body>
  </RimGuide.GuideArticleDef>
  <RimGuide.GuideBindingDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_icon_Binding</defName>
    <targetPackage>example.mymod</targetPackage><surface>Settings</surface>
    <control>icon</control><article>Example_icon_Help</article><kind>Explicit</kind>
  </RimGuide.GuideBindingDef>
</Defs>
```

## Verify in game

Ctrl-click inside the top-left square and then outside it. Only the square should open this help topic. If the hook fails, check the game log for `[RimGuide] Hook:` diagnostics and verify the target mod’s actual method signature.

[XML Hooks overview](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks)
