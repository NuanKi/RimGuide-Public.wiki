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

## Organize and reuse content

1. Create a **Book** titled **Example Mod**. Set its documented package to `example.mymod` and its landing article to the ID of your **Reset settings** article.
2. Create a **Folder (Category)** named **Settings** and check that it belongs to your book. Select the article and assign the book and folder in **Metadata** or use the article’s **Folder** selector for the category.
3. Create **Stored text** with a sentence you want to reuse. In an article, use **+ Fragments** to insert it, or write `<Include fragment="YourFragmentId" />` using the fragment’s actual ID.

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

To test, save the draft, reopen the target screen, and Ctrl-click the control. Check that it opens the right article and leaves the ordinary action untouched. Then click normally. If the control is not supported by the picker or the API, see [XML Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks). Hook XML is authored separately from Studio.
