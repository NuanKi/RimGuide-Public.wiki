# Studio Quick Start

Use RimGuide Studio to build and test a guide inside RimWorld. This walkthrough uses a fictional mod, **Example Mod**, with package ID `example.mymod`. Substitute the package ID of an active mod when following along.

## Set up the help pack

1. Enable RimGuide and Harmony, then turn on **Developer Mode** in RimWorld.
2. Open **Options → Mod Settings → RimGuide → Open author workspace**.
3. Open the **Pack** tab. Enter **Example Mod Help** as the title, `example.mymod.guide` as the **Package ID**, and fill in **Author** and **Description**.
4. For a standalone pack made solely for Example Mod, add `example.mymod` to **Required package IDs**. RimGuide is added automatically on export.

| Field | What it identifies |
| --- | --- |
| **Package ID** in the Pack tab | The standalone help pack itself. Give it its own ID. |
| **Documented mods** on an article or book | Where that documentation appears in the guide library. |
| **Required package IDs** | Dependencies of the standalone pack. Per-entry requirements can limit individual content instead. |
| **Target package** on a binding | The mod that owns the control you want to attach help to. |

The **Pack** dropdown in **Content** filters the sidebar. Studio has a local draft workspace. Changing the filter does not switch the workspace or limit what is exported.

## Write your first page

Open **Content → + New article / folder… → Article**. Title it **Reset settings** and add this body:

```markdown
# Reset settings

Reset restores the mod's settings to their defaults.

<Note>Review your current settings before resetting.</Note>
```

In **Metadata**, set **Documented mods (package IDs)** to `example.mymod`. Leave the type as **ART**. Use **Live preview** to check the page, then click **Save** or press **Ctrl+S**. Save stores the local draft.

Next, [organize the guide](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings) and [activate the picker](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#activate-the-in-game-picker). You can start it from **Options → Mod Settings → RimGuide → Pick a control…** in Developer Mode. When the draft is ready, [export and test the standalone pack](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Save-and-Export).

For a list of what you can click in Studio, see the [Editor Reference](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Editor-Reference) and [Insert Presets](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Insert-Presets).
