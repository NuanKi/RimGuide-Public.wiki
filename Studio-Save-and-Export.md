# Save, Validate, and Export

Studio has three distinct outputs:

| Action | Result |
| --- | --- |
| **Live preview** | Renders the selected draft entry in Studio. Use **Test context** for dynamic content. |
| **Save** or **Ctrl+S** | Writes the local developer workspace under the game’s Config folder at `RimGuide/Drafts/workspace.json`. Studio also saves edits automatically. |
| **Write standalone XML help pack** | Writes the installable mod folder to your chosen export destination. |

Saving does not edit the installed mod’s XML. RimGuide loads and previews a valid saved draft when Developer Mode is active at startup or re-enabled. If the draft has errors, the reader can keep the last valid preview in the current session. Attach Help validates its new binding before writing it. Turn off Developer Mode when testing the installed export so the draft cannot mask a problem.

Studio writes new guide entries and bindings, including captured selectors. Editing an installed article or fragment in the draft can export an override for its body or title. To change an installed article’s navigation metadata, duplicate it under a new ID and adjust the copy. [XML hooks](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks) and C# integrations are authored separately.

## Before exporting

- In **Content**, check the book, landing page, article IDs, and bindings. Use **Validation** to inspect draft diagnostics.
- Use **+ Image / Def…** to browse installed assets or import your own image. Existing game, DLC, and mod textures are referenced in place. Explicitly imported images are copied into the export. See [Assets](https://github.com/NuanKi/RimGuide-Public/wiki/Assets).
- To localize an entry, select it in **Content**, open **Translations**, and choose the language folder and field. Review translations when the source changes.

## Write the pack

1. Open **Export** and set **Export destination folder** to a dedicated folder. The default is under the game’s Config folder at `RimGuide/Exports/<pack ID>`.
2. Click **Validate help pack rules** and fix errors. Review warnings and click **Preview export files** to inspect which paths will be created or updated.
3. Click **Write standalone XML help pack**. If the draft or destination changes after preview, preview again.

The output includes `About/About.xml`, `LoadFolders.xml`, and `1.7/Defs/RimGuideContent.xml`. Imported images and translations appear under `1.7/Textures` and `1.7/Languages` when present. Keep the generated `RimGuide.export.json` in the export folder so Studio can identify the files it manages on the next export.

## Test the exported pack

Copy the exported folder into RimWorld’s `Mods` directory. Enable it alongside Harmony, RimGuide, and the target mod, then restart with Developer Mode off. Open the guide library and check the landing page, follow a link, test a binding, and select a dynamic entry if your pack has one.

To ship this content inside your own mod, use [Ship a Guide with Your Mod](https://github.com/NuanKi/RimGuide-Public/wiki/Ship-a-Guide-with-Your-Mod).
