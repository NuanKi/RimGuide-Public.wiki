# Def Collections and Resolvers

Use a **collection** for a mod-defined group of existing Defs. Use a **resolver** to change how RimGuide finds a Def or displays its label, description, icon, or counterpart. See [the ASGS catalog example](https://github.com/NuanKi/RimGuide-Public/wiki/Context-and-Dynamic-Guides#build-a-sidebar-from-your-own-catalog) for a collection and matching XML.

### Provide a label for one Def

```csharp
using RimGuide;
using Verse;

internal sealed class ExampleLabelResolver : IGuideDefResolver
{
    public bool TryGetLabel(Def def, out string? label)
    {
        label = def is ThingDef && def.defName == "Example_Solar"
            ? "Example solar panel"
            : null;
        return label != null;
    }
}
```

Register with `GuideApi.RegisterDefResolver(new ExampleLabelResolver())`. Decline unrelated Defs so other resolvers and default labels still work.

With an article whose target is the `Example_Solar` ThingDef, `<Value name="label" />` should show **Example solar panel**. An unrelated ThingDef should retain its regular label. See [resolver signatures and lookup order](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#def-collections-and-resolvers).
