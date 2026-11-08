# ART and DYN in Studio

| Type | What the reader shows |
| --- | --- |
| **ART** | One article. It can still display context passed by a control or a link. |
| **DYN** | A folder with one entry per Def in a named collection. The entries can share one article template. |

A [normal folder](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#create-a-normal-folder) groups articles you assign to it. It can contain ART entries and DYN folders.

## Create a dynamic folder

Choose **Content → + New article / folder… → Dynamic Def Folder Article**. Studio starts it with `ThingDef`. Use the article’s **Type** dropdown to choose a narrower game Def type or a registered custom source. That selection sets the `folder-defs:<name>` tag. Selecting **ART** switches off the dynamic folder.

The quick list includes available types from this set: `ThingDef`, `RecipeDef`, `ResearchProjectDef`, `HediffDef`, `TraitDef`, `PawnKindDef`, `AbilityDef`, `GeneDef`, `XenotypeDef`, and `PreceptDef`. **DYN · Other Def type…** lists the game’s known Def database types. Custom source names appear separately.

The starter body uses a dynamic first heading. Keep that pattern if you want the reader to resolve the item’s title and show its item switcher:

```markdown
# <Value name="label" fallback="Selected item" />

<Value name="description" fallback="Choose an item in the sidebar." />
```

Use **Live preview → Test context** to choose two different Defs. Compare their labels and descriptions. Select **None (static preview)** to check the fallback text.

## Use a custom DYN collection from the API

The [Example Mod catalog](https://github.com/NuanKi/RimGuide-Public/wiki/Context-and-Dynamic-Guides#build-a-sidebar-from-your-own-catalog) registers `Example_Buildings` from a list the mod supplies. Call its registration method once with a callback returning two eligible building Defs. Then reopen **Type** and choose **DYN · Example_Buildings (Custom Def source)**. Preview both entries in **Test context**.

The export keeps `folder-defs:Example_Buildings`. The mod supplies the list at runtime. If the name is missing, check that the provider registered it. If the folder is empty, check the callback’s results. After changing the list, call `GuideApi.InvalidateContent()` and check the sidebar again.

A wildcard card such as `<DefCard type="Example_Buildings" def="*" />` displays the collection **inside** the article. The tag generates entries **in the sidebar**. You can use either or both.

### Real-world example: ASGS

ASGS registers `ASGS_Storage` using its own catalog of eligible storage buildings. Its guide uses that key for both a dynamic sidebar and a wildcard Def card. The key names a collection of existing Defs. This is an illustration of the same pattern, and the Example Mod walkthrough works with its own source.

## Customize one item

Select a Def under the dynamic folder in Studio, or choose a **Test context** on its template. Click **Customize ‘item name’…**. Studio creates an article with ID `TemplateArticleId_DefName`. It copies the template and makes its label and description editable text. Other value lookups can still resolve from the selected item.

Save, then open the guide and compare the customized entry with an untouched sibling. Only the customized item should use the new text.
