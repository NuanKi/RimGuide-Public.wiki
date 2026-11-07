# Control Hooks

Use a control hook to assign a stable ID to a drawing method. Target a method specific to this control so other buttons do not pick up the same ID.

| Field | Meaning |
| --- | --- |
| `method` | Required `Namespace.Type:Method`. Uses a Rect argument or a supported Vector2 position. |
| `control` | Fixed binding ID used when no contextual or text match supplies one. |
| `text` | Name or index of the displayed text parameter. |
| `inContext` | ID to use inside an active context. `$last` reuses the last matched ID in that context, falling back to `control`. |
| `contextOnly` | Restricts the hook to an active context of the same hook. Use it for shared widgets. |

## Example

This example assumes the fictional mod `example.mymod` declares `void DrawReset(Rect rect)` on `Example.Settings`. See the [test fixture](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks#try-the-four-examples) or adapt the names to the actual target mod. Use this as a standalone XML file loaded when RimGuide and the target mod are active.

```xml
<Defs>
  <RimGuide.GuideHookDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_reset_Hook</defName>
    <targetPackage>example.mymod</targetPackage>
    <surface>Settings</surface>
    <controls><li>
      <method>Example.Settings:DrawReset</method><control>reset</control>
    </li></controls>
  </RimGuide.GuideHookDef>
  <RimGuide.GuideArticleDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_reset_Help</defName>
    <label>Control Hooks example</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <body><![CDATA[# Control Hooks example

This guide describes the selected control.
]]></body>
  </RimGuide.GuideArticleDef>
  <RimGuide.GuideBindingDef MayRequire="nuanki.rimguide,example.mymod">
    <defName>Example_reset_Binding</defName>
    <targetPackage>example.mymod</targetPackage><surface>Settings</surface>
    <control>reset</control><article>Example_reset_Help</article><kind>Explicit</kind>
  </RimGuide.GuideBindingDef>
</Defs>
```

## Verify in game

Ctrl-click the reset rectangle and check that the help opens. Verify the ordinary button still works. If the hook fails, check the game log for `[RimGuide] Hook:` diagnostics and verify the target mod’s actual method signature.

[XML Hooks overview](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks)
