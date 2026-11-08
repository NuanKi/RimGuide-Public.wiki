# Studio Insert Presets

In a body editor, use the eight **+** menus to insert editable source. Most presets append at the end of the body. **Dynamic → Title · Item label** prepends a heading. Replace sample IDs, paths, values, and text with your own, then check **Live preview**.

| Menu | Presets and generated choices |
| --- | --- |
| **+ Callouts** | Note, Tip, Warning, Important, Caution. Each inserts the corresponding block around placeholder text. |
| **+ Logic** | If and Unless conditions, If Mod Active and Unless Mod Active, and context checks for **has-target** and **has-source**. Replace the sample package ID or condition. |
| **+ Dynamic** | Item title heading, label, description, source mod, all base stats, one stat, target field/property/approved computed value, hooked row member, custom value provider. Set the actual member, stat Def name, or provider ID and value key. |
| **+ Inlines** | Action button, texture icon, keyboard key, formatted values for hours, hours as days, percent, number, and ticks. See the corrections and units below. |
| **+ Image / Def…** | Opens the [asset browser](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Editor-Reference#asset-browser). Insert an image or a Def icon, or import an image into the draft. |
| **+ Def Cards** | Browse and pick a resource, or insert a wildcard Def card for a supported common Def type or registered custom Def source. Change `filter` or `fallback` if needed. For a single full Def card, recipe card, or stat table, use **+ Format**. |
| **+ Fragments** | Insert a live reference to a stored fragment or create a new fragment. Select the article again after creating the fragment and insert the reference. |
| **+ Format** | Opens the text, layout, resource, and fragment presets below. |

## Text and layout in + Format

| Group | Presets |
| --- | --- |
| Text | Heading with a stable anchor, Subheading, Paragraph, Bold text, Italic text, Bullet list, Table. |
| Callouts | Note, Tip, Warning, Important, Caution. |
| Layout | Two-column row, Tabs with Overview and Details, Collapsible details, Side-by-side (Image + Text). Rows can wrap when the reader is narrow. |
| Images | Image (Centered), Image (With Caption), Image (Custom Width & Margin). |
| Def views | Def icon, Def card, Recipe card, Statistics (a stat table). |
| Stored text | **Reuse stored text** inserts a live fragment reference. **Insert copy** pastes an independent copy of the current body. These choices appear when fragments exist. |

For example, choose **Heading**, then replace its title and anchor. Use that anchor in a guide link:

```markdown
# Settings {#settings}

**Changes apply after you confirm.**

[Jump to Settings](guide:Example_Intro#settings)
```

Use the ID of an actual article. A fragment reference such as `<Fragment id="Example_SharedTip" />` follows later edits to that fragment. Pasted text stays independent.

## Fix up starter markup

Some presets are templates you must edit before publishing:

- **Action Button:** Replace the supplied ritual article ID. Use `<Action link="guide:Example_Intro#settings" label="Settings" />` with your own destination.
- **Keyboard Key:** The inline form accepts the preset’s `keys` attribute within a line of text. Use the singular `key` attribute on a standalone block, as in `<Kbd key="Ctrl+Click" />`.
- **Texture Icon:** Inline icons accept the preset’s `name` attribute within a line of text. For a standalone texture block, supply `path`. Pick a resource you can verify in the asset browser.
- **Number:** Use a supported numeric format such as `N0` or `F1` for numeric values. The preset's `format="number"` is not a dedicated numeric formatter.
- **Hours and ticks:** A bare number formatted with `hours` is already in hours. Use `ticks-to-hours` for a tick count, or `hours-to-days` for an hour count. `ticks` displays a rounded tick count. `percent` expects a fraction such as `0.75` for 75%.

Check dynamic snippets with and without **Test context**. If a value depends on a hooked source object or a custom provider, test the actual control too. The Def preview alone does not create that source object.

See [Guide XML and Markup](https://github.com/NuanKi/RimGuide-Public/wiki/Guide-Authoring) and [Values and Conditions](https://github.com/NuanKi/RimGuide-Public/wiki/Values-and-Conditions) for syntax and examples.
