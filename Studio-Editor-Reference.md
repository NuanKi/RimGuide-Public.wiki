# Studio Editor Reference

Open **Options → Mod Settings → RimGuide → Open author workspace** with Developer Mode enabled. Follow [Studio Quick Start](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Quick-Start) for a first pack.

Use **Pick a control…** in RimGuide's mod settings or in Studio to [activate the picker](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#activate-the-in-game-picker). If a pack filter hides an entry, click **×** beside **Pack** to show all help packs. Article and book metadata also offer labeled selectors for the book and landing article IDs.

## Tabs and shared controls

| Control | What it does |
| --- | --- |
| **Content** | Create and edit articles, categories, books, stored text, bindings, styles, and overrides. |
| **Pack** | Edit the pack title, package ID, author, description, and required packages. **Compare with external draft file…** shows differences if the draft changed on disk. Review the differences, then use **Reload external version** or **Keep and save my version**. |
| **Translations** | Select an entry in Content first. Choose the language folder and field, then enter translated text. **Use source text / create translation** starts with a copy of the source. **Mark translation reviewed** acknowledges changes to the source. |
| **Export** | Set the output folder, validate, review the planned files, then write the standalone pack. See [Save, Validate, and Export](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Save-and-Export). |
| **Pick control…** | Closes Studio and starts the in-game picker for a mod or any loaded mod. See [Entries and Bindings](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#attach-a-control). |
| **Save**, **Undo**, **Redo** | Save the local workspace or step through draft edits. The shortcuts are Ctrl+S, Ctrl+Z, and Ctrl+Y. Studio also autosaves. |
| **Reset drafts** | After confirmation, clears the local content entries and overrides. It retains the workspace metadata, imported image list, and translations. Export any content you need to keep first. |

## Content sidebar and editor

- **Pack** offers **All help packs**, **Workspace**, and package entries from loaded content. It filters the visible entries without switching the workspace or restricting export. **Articles** browses articles by folder, **Dynamic** focuses on dynamic entries, and **All** exposes the other entry types as well.
- **+ New article / folder…** opens the entry menu. See [the list of entry types](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings). The sidebar marks articles **ART**, normal category folders **FLD**, dynamic folders **DYN**, their generated entries **DEF**, and their customized entries **OVR** when it shows badges in place of icons.
- **Title**, **Folder**, and **Type** are quick article controls. **Metadata** edits the title, summary, book, category, tags, documented mods, and requirements. For other entry types, select the entry to see its own fields.
- **Duplicate** creates a draft copy under a new ID. Update links and bindings that should point to the copy. **Remove** asks before removing the local draft entry or override. **Validation** saves and shows diagnostics, including picker diagnostics.
- **Live preview** renders the body alongside the editor when the window is wide enough. **Test context** offers a static preview, sample game Defs, and entries from the selected article’s dynamic collection when applicable. Select a dynamic item and use **Customize ‘item name’…** to create an item-specific page.
- Use the [insertion toolbar](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Insert-Presets) to add snippets to the source editor. The current Studio UI exposes the source editor. It has no Source/Blocks switch.

### Fields by entry type

| Entry | Fields to check |
| --- | --- |
| Article | Title, summary, book, category, tags, documented mods, and required packages. |
| Book | Title, description, landing article ID, documented mods, order, and required packages. |
| Folder | Folder title, book ID, parent folder ID, and display order. See [normal folder behavior](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#create-a-normal-folder). |
| Stored text | Body, required packages, and parameters as one `name=default` per line. **Where is this stored text used?** shows its references. |
| Binding | Target package, surface, control ID, article ID, heading anchor, priority, and required packages. Captured bindings can also have a call-site selector. |
| Style | Accent, muted and warning colors, plus spacing. For a callout, reference the style by ID using `style="YourStyleId"`. |
| Override | Target article or fragment ID, replacement body, and optional replacement title. |

The **Translations** field selector offers article label, summary, and body; book label and description; category label; fragment body; and override title and body. Check **Source reference** as you translate. When exporting, translations must refer to fields included in the exported pack.

For a captured binding, Studio exposes the drawing type, method and widget signatures, call-site ordinal, method fingerprint, and optional exact displayed text. The binding kind is shown as a label. If a mod update invalidates the selector, pick the control again and remove the old draft binding after testing the replacement.

## Asset browser

Open **+ Image / Def…**, or **+ Def Cards → Browse & pick a single Def card…**. Both open the resource picker. **Insert selected resource** inserts the markup for the selected resource. Choosing a Def here produces a **Def icon**. Use **+ Format → Def card** and edit its type and Def name if you want a full card for one Def.

| Control | Options |
| --- | --- |
| Search, **Type**, package | Search and narrow to All, Def, Texture, Imported, or Extension resources and to the owning package. |
| **Only already loaded textures** | Restrict the browser to resources marked already loaded. |
| **Follow normal game texture overrides** | Use normal game lookup for the image instead of first looking in the named source package. |
| **Alignment** | Left, Center, Right. |
| **Size** | Default (natural/auto), Icon (24px), Small (120px), Medium (240px), Large (400px), Full (100% width). The layout can constrain the rendered size. |
| **Margin** | None (0), Normal, Wide (16). |
| **Import image** | Enter an absolute PNG or JPEG file path. Import adds it to the draft’s assets. Select the imported resource and insert it separately. |

Game and mod textures are referenced in place. Imported files are copied on export. See [Assets](https://github.com/NuanKi/RimGuide-Public/wiki/Assets) for image markup and custom API asset sources.
