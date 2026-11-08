# Guide XML and Markup

For the in-game editor, start with [Studio Quick Start](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Quick-Start). This page describes the XML files you can write by hand or inspect after exporting.

Start with [Controls and XML Bindings](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings) for a minimal working article. To organize a larger guide, add a book, categories, and reusable fragments. Article and fragment bodies can use CDATA for Markdown and guide markup.

| Def | Purpose and fields |
| --- | --- |
| `GuideBookDef` | `label`, `description`, `landingArticle`, `order`, `targetPackages`. Groups the documentation for a mod. |
| `GuideCategoryDef` | `label`, `book`, `parent`, `order`. Organizes articles within a guide. |
| `GuideArticleDef` | `label`, `summary`, `body`, `book`, `category`, `tags`, `targetPackages`. Defines a readable page. |
| `GuideFragmentDef` | `body` and optional `parameters` with `name` and `defaultValue`. Reusable content for multiple articles. |
| `GuideBindingDef` | `targetPackage`, `surface`, `control`, `article`, `anchor`, `kind`, `priority`, and an optional captured `selector`. Maps help gestures to articles. |
| `GuideStyleDef` | `accent`, `muted`, `warning`, `spacing`. Named presentation settings. |
| `GuideOverrideDef` | `target`, `body`, and optional `title`. Supplies a replacement for an existing article or fragment. |
| `GuideHookDef` | Connects existing drawing methods to guide bindings. See [XML Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/XML-Hooks). |

Use unique `defName` values. Articles can inherit the target packages of their book. Load the XML conditionally if RimGuide is optional. Use `requiredPackages` where content requires another active package.

```xml
<Defs>
  <RimGuide.GuideBookDef>
    <defName>Example_Book</defName><label>Example Mod</label>
    <landingArticle>Example_Intro</landingArticle>
    <targetPackages><li>example.mymod</li></targetPackages>
  </RimGuide.GuideBookDef>
  <RimGuide.GuideCategoryDef>
    <defName>Example_Start</defName><label>Start here</label>
    <book>Example_Book</book><order>0</order>
  </RimGuide.GuideCategoryDef>
  <RimGuide.GuideFragmentDef>
    <defName>Example_SharedTip</defName>
    <body><![CDATA[<Tip>Settings apply after you confirm your changes.</Tip>]]></body>
  </RimGuide.GuideFragmentDef>
  <RimGuide.GuideArticleDef>
    <defName>Example_Intro</defName><label>Introduction</label>
    <book>Example_Book</book><category>Example_Start</category>
    <body><![CDATA[# Introduction

<Include fragment="Example_SharedTip" />

[Go to settings](guide:Example_Intro#settings)

## Settings

See the options in the settings window.
]]></body>
  </RimGuide.GuideArticleDef>
</Defs>
```

## Article markup

Use Markdown headings, lists, tables, links, emphasis, and code for ordinary prose. Use guide tags for features that need game data or a specialized layout.

| Use case | Markup |
| --- | --- |
| Link to an article, heading, or book | `[Settings](guide:Example_Intro#settings)`, `[Home](book:Example_Book)` |
| Reuse text | `<Include fragment="Example_SharedTip" />` |
| Notes and warnings | `<Note>…</Note>`, `<Tip>…</Tip>`, `<Warning>…</Warning>` |
| Conditional package content | `<IfModActive package="example.mymod">…</IfModActive>` |
| Def card | `<DefCard type="ThingDef" def="SolarGenerator" />` |
| Collapsible section | `<Details title="More">…</Details>` |
| Article button | `<Action label="Settings" link="guide:Example_Intro#settings" />` |
| Other Def views | `<DefLink type="ThingDef" def="Steel" />`, `<DefDescription type="ThingDef" def="Steel" />`, `<RecipeCard def="Make_StoneBlocksAny" />`, `<StatTable type="ThingDef" def="Steel" />` (also `<Stats … />`). |
| Layout | Put content in `<Row>` or `<Column>`. For tabs, use `<Tabs>` containing `<Tab title="Overview">…</Tab>`. |
| Input hint | `<Kbd key="Ctrl+Click" />`. |
| Context and conditions | See [Values and Conditions](https://github.com/NuanKi/RimGuide-Public/wiki/Values-and-Conditions). |
| Dynamic item browser | See [Context and Dynamic Guides](https://github.com/NuanKi/RimGuide-Public/wiki/Context-and-Dynamic-Guides). |
| Textures, Def icons, and custom drawers | See [Assets](https://github.com/NuanKi/RimGuide-Public/wiki/Assets) and [Custom Cards](https://github.com/NuanKi/RimGuide-Public/wiki/Custom-Cards). |

Open the **Example Mod** book. The landing page should show the shared tip. Click **Go to settings** and verify it jumps to the Settings heading.

## Parameterized stored text

Set a fragment parameter named `button` with default `Apply`. Write `Click {{button}} to continue.` in the fragment body. Include the same fragment with another label:

```xml
<Fragment id="Example_SharedTip" param:button="Save" />
```

Use the ID of the fragment you edited. This is RimGuide markup inside an article body, where the parser accepts the `param:` prefix. Keep the markup inside the XML body’s CDATA section.
