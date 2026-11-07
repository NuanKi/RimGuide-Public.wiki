# Values and Conditions

Start with values already available in the guide context. Add a custom provider when your mod needs to compute text for the guide.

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

Register the instances once when RimGuide is available. The example provider reads `profile` from the context so you can verify the output with the same value as above. In a real provider, replace that lookup with your own read-only data source.

```xml
<If provider="example.mymod" name="has-profile">
  <Value provider="example.mymod" name="profile" fallback="Unavailable" />
</If>
<If name="example.has-target">A target is available.</If>
```

### Expected results

With `profile` set to `Default`, the provider example displays **Default**. With no profile, its conditional block is hidden. The second block appears only while a target exists. Use an unconditional `<Value>` with a `fallback` if you want a message when the value is unavailable.

For formatting, condition precedence, and computed read accessors, see [the API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#values-conditions-and-read-accessors).
