# Values and Conditions

Display live values or show content conditionally.

## Values, conditions, and read accessors

The [extension interfaces](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideHooksApi.cs) receive nullable context. Return `false` from a `Try…` method to decline a lookup. Keep callbacks read-only and safe to call again as content refreshes.

### Value providers

```csharp
interface IGuideValueProvider
{
    string Id { get; }
    bool TryGet(string name, GuideContext? context, out string value);
    bool TryGetCondition(string name, GuideContext? context, out bool value);
    bool TryGetFormatted(string name, string? format, IFormatProvider? formatProvider,
        GuideContext? context, out string value);
}
```

Implement `TryGet` for named text. In `TryGetCondition`, the return value says whether the condition was recognized, and the output is its truth value. `TryGetFormatted` has a default implementation that calls `TryGet` and returns the raw text. When a format is supplied, the renderer first calls `TryGetFormatted` with invariant culture. If it declines, the renderer tries `TryGet` and applies its built-in formatter.

For a provider registered as `example.mymod`, the XML names the provider and the values or conditions it handles.

```xml
<If provider="example.mymod" name="has-output">
  Current output: <Value provider="example.mymod" name="output" fallback="Unavailable" />
</If>
```

- `const string DefaultProvider = "rimguide"` is the default for `<Value>`, `<If>`, and `<Unless>`. Set `provider="example.mymod"` to use a custom provider. A missing or failing value lookup uses `fallback`, which defaults to an em dash.
- The built-in provider checks `Values` first. It supports Def values such as `label`, `description`, `defName`, `mod`, and `packageId`. Use `field:Member.Path` for a target member, `source:Member.Path` for a source member, and `object:key:Member.Path` for a named object. Built-in conditions include `has-target`, `has-source`, and `has:ValueName`.
- `void RegisterProvider(IGuideValueProvider provider)` registers a nonblank, case-sensitive ID. Duplicate IDs throw `InvalidOperationException`. Successful registration invalidates content.
- `bool UnregisterProvider(string id)` returns whether it removed a provider and invalidates on removal. `bool TryProvider(string id, out IGuideValueProvider provider)` looks up the exact ID.

### Condition evaluators and read accessors

```csharp
interface IGuideConditionEvaluator
{
    string Id { get; }
    bool Evaluate(GuideContext? context);
}
```

- `void RegisterConditionEvaluator(IGuideConditionEvaluator evaluator)` registers or replaces an evaluator by case-sensitive ID and invalidates content. The renderer tries the evaluator whose ID equals the condition's `name` before asking the named value provider. A registered evaluator's `false` result is final. Failed lookups or exceptions evaluate to false, which an `Unless` block inverts.
- `bool UnregisterConditionEvaluator(string id)` removes an evaluator and invalidates on success. `bool TryConditionEvaluator(string id, out IGuideConditionEvaluator evaluator)` looks up an exact ID.
- `void RegisterReadAccessor(Type type, string member, Func<object, object?> read)` registers or replaces a computed member for a type and case-insensitive member name and invalidates content. The default provider can read fields and properties. Register a read accessor when help needs a computed value. Never register a callback that changes settings or performs gameplay actions.
- `bool TryReadAccessor(object target, string member, out object? value)` checks the runtime type and then its base classes, invokes the first registered reader, and returns whether one was found. A reader may return null, and exceptions propagate to the caller of this method. There is no public accessor removal method.

### Show a value without a custom provider

```csharp
var context = new GuideContext().WithValue("profile", "Default");
GuideApi.Label(rect, "Active profile", "Profile", context);
```

```xml
<If name="has:profile">
  Active profile: <Value name="profile" fallback="Unavailable" />
</If>
```

Call the label within the correct scope and give `Profile` a binding.

### Implement a provider and condition evaluator

```csharp
using RimGuide;

internal sealed class ExampleProfileProvider : IGuideValueProvider
{
    public string Id => "example.mymod";

    public bool TryGet(string name, GuideContext? context, out string value)
    {
        value = "";
        if (name != "profile" || context == null ||
            !context.Values.TryGetValue("profile", out var profile))
            return false;
        value = profile;
        return true;
    }

    public bool TryGetCondition(string name, GuideContext? context, out bool value)
    {
        value = false;
        if (name != "has-profile") return false;
        value = TryGet("profile", context, out var profile) && profile.Length > 0;
        return true;
    }
}

internal sealed class ExampleTargetCondition : IGuideConditionEvaluator
{
    public string Id => "example.has-target";
    public bool Evaluate(GuideContext? context) => context?.TryGetTarget(out _) == true;
}
```

Register instances with `RegisterProvider` and `RegisterConditionEvaluator` respectively. Pass the profile via `GuideContext.WithValue`.

```xml
<If provider="example.mymod" name="has-profile">
  <Value provider="example.mymod" name="profile" fallback="Unavailable" />
</If>
<If name="example.has-target">A target is available.</If>
```

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference)
