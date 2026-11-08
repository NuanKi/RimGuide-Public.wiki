# ART and DYN in Studio

| Type | What the reader shows |
| --- | --- |
| **ART** | One article. It can still display context passed by a control or a link. |
| **DYN** | A folder with one entry per Def in a named collection. The entries can share one article template. |

## Create a dynamic folder

Choose **Content → + New article / folder… → Dynamic Def Folder Article**. Studio starts it with `ThingDef`. Use the article’s **Type** dropdown to choose a narrower game Def type or a registered custom source. That selection sets the `folder-defs:<name>` tag. Selecting **ART** switches off the dynamic folder.

The starter body uses a dynamic first heading. Keep that pattern if you want the reader to resolve the item’s title and show its item switcher:

```markdown
# <Value name="label" fallback="Selected item" />

<Value name="description" fallback="Choose an item in the sidebar." />
```

Use **Live preview → Test context** to choose two different Defs. Compare their labels and descriptions. Select **None (static preview)** to check the fallback text.

## Use a custom DYN collection from the API

**ASGS** registers `ASGS_Storage` from its own catalog of eligible storage buildings. That name refers to a collection of existing Defs, so the author doesn’t have to browse all `ThingDef` entries or define a new Def class.

With ASGS and RimGuide enabled, open the article’s **Type** dropdown and select **DYN · ASGS_Storage (Custom Def source)**. Choose a building in **Test context**. The exported article keeps the tag `folder-defs:ASGS_Storage`. ASGS supplies the actual collection at runtime.

If the name is missing, check that the providing mod is active and has registered the source. If the name is listed but has no eligible entries, check the provider’s catalog. To supply your own list, see [Context and Dynamic Guides](https://github.com/NuanKi/RimGuide-Public/wiki/Context-and-Dynamic-Guides) for the registration example and when to call `InvalidateContent()`.

## Customize one item

Select a Def under the dynamic folder in Studio, or choose a **Test context** on its template. Click **Customize ‘item name’…**. Studio creates an article with ID `TemplateArticleId_DefName`. It copies the template and makes its label and description editable text. Other value lookups can still resolve from the selected item.

Save, then open the guide and compare the customized entry with an untouched sibling. Only the customized item should use the new text.
