# Ship a Guide with Your Mod

Choose the layout based on what you distribute.

| Layout | Use it when |
| --- | --- |
| **Standalone help pack** | You want players to enable a separate mod. Use Studio’s exported folder with its generated metadata and dependencies. |
| **Embedded guide** | You want your own mod to include documentation that appears when RimGuide is active. Copy the guide content into the host mod’s conditional load folder. |

## Embed an optional guide

1. Export to a separate staging folder using [Studio’s export workflow](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Save-and-Export).
2. Copy the generated `1.7/Defs/RimGuideContent.xml` to `1.7/Mods/RimGuide/Defs/` in your mod. Copy accompanying guide textures and translations to `Textures/` and `Languages/` under the same conditional root, if present.
3. Keep your host mod’s existing `About.xml` and load configuration. Merge this line into the existing `v1.7` list in its `LoadFolders.xml`:

```xml
<li IfModActive="nuanki.rimguide">1.7/Mods/RimGuide</li>
```

If the mod has no `LoadFolders.xml` and all its normal loadable content is under `1.7/`, use this full file. If your mod also loads content from other folders or the mod root, preserve those paths.

```xml
<loadFolders>
  <v1.7>
    <li>1.7</li>
    <li IfModActive="nuanki.rimguide">1.7/Mods/RimGuide</li>
  </v1.7>
</loadFolders>
```

Example layout:

```text
ExampleMod/
  About/About.xml
  LoadFolders.xml
  1.7/
    Assemblies/
    Mods/RimGuide/
      Defs/RimGuideContent.xml
      Textures/                 (if needed)
      Languages/                (if needed)
```

Use your host mod’s package ID for bindings that target its controls. If your article markup explicitly names the standalone pack as the owner of an imported image, update that package reference to the host mod’s package ID and verify the image in-game. The host mod owns the embedded files.

The standalone export’s `About.xml`, root `LoadFolders.xml`, and `RimGuide.export.json` belong to the export folder. Keep the host’s metadata and merge the conditional entry above.

## Connect it to the UI

- **XML only:** The conditional folder loads the guide when RimGuide is active. Set **Documented mods** on the article or book if it should appear under a specific mod. Control help also needs a matching binding and a control supplied by a supported hook, a captured selector, or an integration.
- **Optional C# support:** Use the [optional bridge](https://github.com/NuanKi/RimGuide-Public/wiki/Quick-Start) so the host assembly can load without RimGuide. If you provide a custom DYN collection, register it when RimGuide is present. The XML tag refers to its registered name.
- **Required C# support:** If your mod deliberately requires RimGuide, declare it in the host’s dependencies and reference the public API for compilation with copy-local disabled. Players load the API from RimGuide’s own installation.

## Test both states

With RimGuide enabled, restart and open the guide. Check the book, images, translations, dynamic entries, and help controls. If support is optional, disable RimGuide, restart, and confirm the host mod loads and its ordinary controls work. Enable only one copy of the guide so duplicate Def IDs do not collide.
