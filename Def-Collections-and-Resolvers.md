# Def Collections and Resolvers

Expose a curated list or customize how RimGuide looks up Defs.

## Def collections and resolvers

Use a named collection to expose a curated set. Use a resolver when you also need custom single-item resolution, labels, descriptions, icons, or counterpart relationships. See [registration code](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideApi.cs).

| Signature | Behavior |
| --- | --- |
| `void RegisterDefSource(string typeName, Func<IEnumerable<Def>> provider)` | Registers or replaces a case-insensitive collection name and invalidates content. |
| `bool UnregisterDefSource(string typeName)` | Returns whether it removed a source and invalidates on removal. |
| `bool TryResolveDefSource(string typeName, out IEnumerable<Def>? defs)` | Calls and materializes the source. A registered empty or null sequence succeeds with an empty result. Missing sources or callback/enumeration failures return false and null. Failures are logged. |
| `Def[] MaterializeDefs(IEnumerable<Def>? source)` | Returns a materialized array, removing nulls and duplicates. A null input yields an empty array. More than 100,000 input entries throws before filtering. Direct callers handle enumeration errors. |
| `IReadOnlyList<string> CustomDefTypeNames { get; }` | Snapshot of registered collection names. |
| `void RegisterDefResolver(IGuideDefResolver resolver)` | Adds a resolver if not already registered, sorts by descending priority, and invalidates on addition. |
| `bool UnregisterDefResolver(IGuideDefResolver resolver)` | Removes the resolver and invalidates on success. |
| `IReadOnlyList<IGuideDefResolver> DefResolvers { get; }` | Snapshot in descending priority order. Avoid relying on tie order. |

```csharp
interface IGuideDefResolver
{
    int Priority { get; }
    bool TryResolveDef(string typeName, string defName, out Def? def);
    bool TryResolveDefs(string typeName, out IEnumerable<Def>? defs);
    bool TryFindCounterpart(Def def, out Def? counterpart);
    bool TryGetIcon(Def def, out Texture2D? icon);
    bool TryGetLabel(Def def, out string? label);
    bool TryGetDescription(Def def, out string? description);
}
```

All members have defaults. `Priority` defaults to zero and the `Try…` methods decline with null outputs. Implement only the operations you need. For Def lookup and enumeration, RimGuide tries resolvers first, then registered collections, then the game Def database. A successful empty resolver collection can intentionally replace the default results. The presentation methods supply a counterpart Def, texture, display label, or description respectively, with the runtime applying its normal fallback when they decline.

### Example: register a catalog

```csharp
GuideApi.RegisterDefSource("Example_Buildings", () => eligibleBuildings);
```

After changing which Defs are eligible, call `GuideApi.InvalidateContent()`. See [Context and Dynamic Guides](https://github.com/NuanKi/RimGuide-Public/wiki/Context-and-Dynamic-Guides) for the matching `folder-defs:Example_Buildings` article.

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

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference)
