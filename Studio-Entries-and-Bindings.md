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

**If you want to pick a control in-game**, use Studio’s **Pick control…**, choose the mod, and select a supported control in its UI. In the picker dialog, choose your article or create a new one, then click **Save & preview in-game**. The dialog identifies an explicit API control when available. Other supported widgets may be captured by their drawing call site. Captured selectors can need repair if the target mod changes its UI.

While the picker is active, hover a supported control and hold the configured help modifier while left-clicking, or press **F8** over the control. Press **Ctrl+Tab** to cycle overlapping candidates even if you use Alt for help clicks. **Esc** cancels.

Leave **Apply to all matching instances of this call site** checked to enable saving. If the picker offers **Only when label is …**, you can narrow a captured binding to that label. A translated or changing label can affect such a match. **Open in RimGuide Studio** saves the binding and opens its article for editing.

To test, save the draft, reopen the target screen, and Ctrl-click the control. Check that it opens the right article and leaves the ordinary action untouched. Then click normally. If the control is not supported by the picker or the API, see [XML Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks). Hook XML is authored separately from Studio.
