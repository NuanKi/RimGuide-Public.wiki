# Studio Entries and Bindings

Continue from [Studio Quick Start](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Quick-Start). In **Content**, use **+ New article / folder…** to add entries.

| Entry | Use it for |
| --- | --- |
| **Article** | A single help page. |
| **Dynamic Def Folder Article** | A template with one sidebar item per Def. See [ART and DYN](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-ART-and-DYN). |
| **Book** | A collection of articles with a landing page. |
| **Folder (Category)** | A sidebar group within a book. |
| **Stored text** | A reusable fragment you can include in several articles. |
| **Binding** | The connection between a control and an article. |
| **Style** | A named palette for supported guide markup. |
| **Override** | Replacement content for an existing entry. |

## Create a normal folder

1. Create a **Book** titled **Example Mod**. Set **Documented mods (package IDs)** to `example.mymod` and **Landing article ID** to your **Reset settings** article ID.
2. Create a **Folder (Category)** named **Settings**. Set its **Book ID** to the Example Mod book ID. Leave **Parent folder ID** blank and set **Display order** to `10`.
3. Create a second **Article** called **Apply changes**. In both articles’ **Metadata**, set **Book ID** to the book and **Folder (Category ID)** to Settings. Alternatively, choose Settings from the **Folder** dropdown after setting the article’s book.
4. In **Articles** or **All**, expand the Settings folder and check that both articles appear. Use its disclosure control to collapse it. To move a page out, choose **Folder → None (top-level)**. To reorder folders, edit **Display order**. Lower numbers come first.

A normal folder holds the articles you assign to it. An empty folder may not appear in the grouped sidebar, since the sidebar builds folders from visible articles. **Parent folder ID** is stored and validated, but the current Studio and reader sidebars display categories at one level. A [DYN folder](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-ART-and-DYN) can sit within a normal category and generates its own item entries.

## Reuse text

Create **Stored text** with a sentence you want to reuse. In an article, use **+ Fragments** to insert it, or write `<Include fragment="YourFragmentId" />` using the actual fragment ID. For an independent copy instead, use **+ Format → Insert copy**. See [Studio Insert Presets](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Insert-Presets).

Studio generates IDs. The editor shows the ID of the selected entry. Copy that ID for links, landing pages, and bindings.

## Attach a control

**If the mod exposes a stable control ID**, create a **Binding** and replace the starter values. For the fictional example use:

| Field | Example |
| --- | --- |
| Target package | `example.mymod` |
| Surface | `Settings` |
| Control | `Reset` |
| Article | The generated ID of **Reset settings** |

The surface and control must match what the mod supplies, including case. A binding alone cannot make an arbitrary rectangle detectable. See [Controls and XML Bindings](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings) for the matching C# setup.

### Activate the in-game picker

1. Activate RimGuide, Harmony, and the target mod. Enable RimWorld's **Developer Mode** in Options.
2. Open **Options → Mod Settings → RimGuide → Pick a control…** and choose the target mod. You can also choose **Pick a control…** in Studio. Studio saves your edits and closes before the picker starts. Choose a specific mod when possible to limit the scan.
3. Return to the target UI. Look for the **RimGuide picker** overlay and hover a supported control. **Ctrl+left-click** or press **F8**. If **Use Alt instead of Ctrl for help** is enabled, use **Alt+left-click**. Press **Ctrl+Tab** to cycle overlapping candidates and **Esc** to cancel.
4. In **Attach Help**, choose an eligible existing article or create a new one. A captured binding applies to matching instances of the drawing call site. **Only when label is…**, when offered, limits it to the displayed text. Translated or changing text can affect the match. Explicit controls use the stable ID exposed by the integration.
5. Click **Save & preview in-game**. This saves the draft for developer preview. Return to the control and use the help click again to open its article. Confirm that an ordinary click still performs its normal action. **Open in RimGuide Studio** saves and opens the article for editing.

**Show help highlights** controls the visual cue for existing help. To attach new help, start the picker. If the overlay reports no supported control, check the selected mod, try another candidate, or see [XML Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks). A UI update may require recapturing a drawing call site.
