# RimGuide API reference

For RimWorld 1.7 mod authors using `RimGuide.Api.dll`, namespace `RimGuide`. The current API major version is **1**. The API lets a mod attach contextual help to its UI, open articles directly, and supply content to the reader. The guide files can ship with the mod or in a separate help pack.

- [Optional integration](#optional-integration)
- [Bind a control to an article](#bind-a-control-to-an-article)
- [Context and dynamic articles](#context-and-dynamic-articles)
- [Opening guides and drawing controls](#opening-guides-and-drawing-controls)
- [Open a setting from a guide](#open-a-setting-from-a-guide)
- [Values, conditions, and read accessors](#values-conditions-and-read-accessors)
- [Def collections and resolvers](#def-collections-and-resolvers)
- [Custom cards and assets](#custom-cards-and-assets)
- [Lifecycle notifications](#lifecycle-notifications)
- [Runtime-facing members](#runtime-facing-members)

## Optional integration

Follow the [Quick Start](https://github.com/NuanKi/RimGuide-Public/wiki/Quick-Start) for the optional bridge and conditional XML loading.

## Bind a control to an article

See [Controls and XML Bindings](https://github.com/NuanKi/RimGuide-Public/wiki/Controls-and-XML-Bindings) for a complete example and the custom-widget drawing sequence.

## Context and dynamic articles

[`GuideContext` and `GuideIdentity`](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideApi.cs) carry the data and identity used to open contextual help. The wrappers build the identity from the current scope and the control ID.

```csharp
readonly record struct GuideIdentity(string PackageId, string SurfaceId, string ControlId);

GuideContext(
    IReadOnlyDictionary<string, string>? values = null,
    object? target = null,
    object? source = null,
    IReadOnlyDictionary<string, object>? customObjects = null)
```

| Member | Behavior |
| --- | --- |
| `IReadOnlyDictionary<string, string> Values { get; }` | A copy of the input string values. Lookups use case-sensitive keys. |
| `bool TryGetTarget(out object? value)` / `bool TryGetTarget<T>(out T? value) where T : class` | Read the weakly held subject, commonly a Def. The generic form also checks its type. |
| `bool TryGetSource(out object? value)` / `bool TryGetSource<T>(out T? value) where T : class` | Read the weakly held host object, for example the settings row. |
| `bool TryGetObject(string key, out object? value)` / `bool TryGetObject<T>(string key, out T? value) where T : class` | Read a named weak reference using a case-insensitive key. |
| `GuideContext WithTarget(object newTarget)` / `GuideContext WithSource(object newSource)` | Return a new context with the given object replaced. |
| `GuideContext WithObject(string key, object customObject)` / `GuideContext WithValue(string key, string value)` | Return a new context with an entry added or replaced. |

Object lookups return `false` if the reference is missing, collected, or of the wrong requested type. Keep long-lived objects alive in the owning mod or pass string snapshots when the data must survive. The `With…` methods carry forward values and other objects still alive at the time of the call.

See [Context and Dynamic Guides](https://github.com/NuanKi/RimGuide-Public/wiki/Context-and-Dynamic-Guides) for the matching C# and XML examples.

## Opening guides and drawing controls

All members below are static on [`GuideApi`](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideApi.cs).

| Signature | Behavior |
| --- | --- |
| `const int ApiVersion = 1` | API major version. A reflection bridge should also verify the exact members it uses. |
| `bool Available { get; }` | Whether the API currently has a runtime host. It does not indicate that a particular article or binding exists. |
| `IDisposable BeginScope(string packageId, string surfaceId)` | Sets the ambient identity for control calls. Use `using` on the UI thread and dispose nested scopes in reverse order. The ambient scope is shared, not thread-local. |
| `bool Handle(Rect rect, string controlId, GuideContext? context = null)` | Returns whether the help gesture owns the control on the current event. With the help modifier held and a matching control under the cursor, it can return true on repaint too. Only a left mouse-down opens contextual help. |
| `void DrawHint(Rect rect, string controlId)` | Draws a bound-control hint on repaint when the modifier and settings permit. No-op without a host. |
| `bool Open(string article, string anchor = "", GuideContext? context = null)` | Opens a loaded article by its bare ID or navigates an existing reader. Returns false if the host or base article is missing. A true return does not guarantee the anchor was reached. The target Def can select a more specific article. |
| `bool Button(Rect rect, string text, string controlId, GuideContext? context = null)` | Draws the button and reports an ordinary click only when help does not own it. |
| `void Label(Rect rect, string text, string controlId, GuideContext? context = null)` | Draws a label with contextual help support. |
| `string TextField(Rect rect, string value, string controlId, GuideContext? context = null)` | Returns the edited value, or the original value when help owns input. |
| `void Checkbox(Rect rect, string label, ref bool value, string controlId, GuideContext? context = null)` | Updates the supplied value on ordinary input and restores it when help owns input. |
| `long ContentRevision { get; }` | Current extension content revision, read atomically. |
| `void InvalidateContent()` | Advances the revision so the renderer refreshes layout and Def caches on next use. It does not reload XML Defs or rebuild the asset catalog. |

## Open a setting from a guide

A mod can register a settings destination resolver for its own package ID. The Reader shows **Open setting** when the resolver returns an action. It calls the resolver while drawing, then runs the action only when the player clicks. Keep lookup fast and free of side effects. Use your mod's normal settings navigation in the action.

```csharp
using System;
using RimGuide;
using Verse;

static void RegisterSettingsNavigation(Func<string, bool> hasItemSettings, Action<string> openItemSettings)
{
    GuideApi.RegisterDestinationResolver("example.mymod", request =>
    {
        if (request.ArticleId != "Example_ItemGuide" ||
            request.Context?.TryGetTarget<ThingDef>(out var item) != true ||
            !hasItemSettings(item!.defName))
            return null;

        string itemId = item.defName;
        return () => openItemSettings(itemId);
    });
}
```

This example works when the player selects an item in a dynamic guide from the browser. `GuideDestinationRequest` contains `ArticleId`, `TargetPackage`, `Context`, and nullable `Origin`. `GuideControlOrigin` contains the clicked `Identity` and nullable `BindingId`. Use the origin to distinguish several settings that share a help article. For a captured widget, the control ID can be empty, so use its binding ID or the item context. Browser visits have no origin. Return null if the supplied information does not identify a destination.

RimGuide looks up the clicked control's package, the current guide scope, or the article's sole target package, in that order. The chosen package must be a target of the current article. An unscoped browser visit with multiple targets leaves the action hidden. Changing the selected dynamic item clears the previous control origin. Back and Forward restore the origin for their respective visits. A regular visit from the sidebar or an article link does not carry the clicked control forward.

- `RegisterDestinationResolver(string packageId, Func<GuideDestinationRequest, Action?> resolver)` registers or replaces the resolver for a case-insensitive package ID.
- `UnregisterDestinationResolver(string packageId)` returns true when it removes a registration.
- `TryGetDestinationResolver(string packageId, out Func<GuideDestinationRequest, Action?>? resolver)` looks up a registered resolver without running it.

The example uses a direct API reference. For an optional integration, resolve the destination types and registration method in your reflection bridge. Check that RimGuide is active and that the method is present before registering. If it is missing, skip the registration and keep your normal settings UI available.

**Example from Controlled Rituals.** Ideology and Anomaly resolve the selected ritual against their own settings catalog. The action opens the mod's settings, fills its search box with the ritual label, and brings the matching card into view. The resolver uses the ritual's identity to select the card even if two rituals have the same label. Search text and scrolling are handled by each mod's settings window.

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

This XML uses the provider implemented in [Values and Conditions](https://github.com/NuanKi/RimGuide-Public/wiki/Values-and-Conditions#implement-a-provider-and-condition-evaluator).

```xml
<If provider="example.mymod" name="has-profile">
  Active profile: <Value provider="example.mymod" name="profile" fallback="Unavailable" />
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

## Custom cards and assets

### Card drawers

```csharp
interface IGuideCardDrawer
{
    string TagName { get; }
    float Measure(float width, IReadOnlyDictionary<string, string> attributes, GuideContext? context);
    void Draw(Rect rect, IReadOnlyDictionary<string, string> attributes,
        GuideContext? context, Action<string> navigate);
}
```

For a registered custom block such as `<ExampleSolarCard />`, `Measure` supplies its height for the available width and `Draw` paints within the allocated rectangle. The renderer can cache measurement and skip offscreen drawing. Use the navigation callback for links such as `guide:Example_ResetHelp#what-changes`. Text painted directly by a custom drawer is outside the reader's built-in text search.

- `void RegisterCardDrawer(IGuideCardDrawer drawer)` adds or replaces a drawer by case-insensitive tag name and invalidates content. Use a distinctive name that avoids built-in tags.
- `bool UnregisterCardDrawer(string tagName)` removes the drawer and invalidates on success. `bool TryCardDrawer(string tagName, out IGuideCardDrawer drawer)` looks up a tag.

### Asset sources

See [asset declarations](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideAssets.cs).

```csharp
sealed record GuideAsset(
    string Id, string Label, string PackageId, string LogicalPath,
    string Kind = "Texture", string DefType = "", string DefName = "",
    string SourceId = "", bool AlreadyLoaded = false);

interface IGuideAssetSource
{
    string Id { get; }
    IEnumerable<GuideAsset> Enumerate();
    bool TryLoad(string assetId, out Texture2D? texture);
}
```

The record's positional properties describe an asset ID, display label, owner package, logical path, kind, optional Def identity, source, and loaded state. Supply stable IDs and metadata from `Enumerate()`. The authoring catalog stamps the source ID when it rebuilds. `TryLoad` receives the asset ID. Return true with a texture on success, or false on failure. RimGuide caches successful custom texture lookups and retries misses on later lookups.

```xml
<Image package="example.mymod" path="Guide/Solar" source="example.mymod.assets" asset="solar" alt="Solar panel" />
```

- `void RegisterAssetSource(IGuideAssetSource source)` adds a source by case-sensitive ID and invalidates rendered content so articles can resolve newly available images. A duplicate throws `InvalidOperationException`. Reopen the asset browser to see newly registered sources in its catalog.
- `bool TryAssetSource(string id, out IGuideAssetSource source)` looks up an exact source ID.
- `IReadOnlyCollection<IGuideAssetSource> AssetSources { get; }` exposes the live values collection. Avoid enumerating while sources are being registered.

## Lifecycle notifications

Subscribe to events on `GuideApi` or register an [`IGuideLifecycleHook`](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideHooksApi.cs). Each interface callback has a default no-op implementation.

| Event | Interface callback | Current trigger |
| --- | --- | --- |
| `event Action<string, GuideContext?>? GuideOpened` | `void OnGuideOpened(string articleId, GuideContext? context)` | A reader is constructed with a starting article, after its initial navigation. Opening the empty library does not raise it. |
| `event Action<string, string, GuideContext?>? ArticleNavigated` | `void OnArticleNavigated(string articleId, string anchor, GuideContext? context)` | Successful article navigation through the reader's normal navigation method. Back and Forward restore history separately. |
| `event Action<GuideContext?>? ContextChanged` | `void OnContextChanged(GuideContext? newContext)` | The item switcher changes the current context. It is not a notification for every context assignment. |
| `event Action? GuideClosed` | `void OnGuideClosed()` | The reader closes. |

`void RegisterLifecycleHook(IGuideLifecycleHook hook)` adds a hook once. `bool UnregisterLifecycleHook(IGuideLifecycleHook hook)` returns whether the hook was removed. Unsubscribe from events or unregister hooks when the receiver is no longer needed. The dispatcher invokes event delegates first, without per-subscriber exception isolation. It catches and logs exceptions from individual interface callbacks. Keep both kinds of listeners fast and exception-safe.

## Runtime-facing members

The [runtime host contract](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideApi.cs) is public so the API assembly can talk to RimGuide's runtime. Integration code normally uses the wrappers and events above.

```csharp
interface IGuideHost
{
    bool Handle(Rect rect, GuideIdentity identity, GuideContext? context);
    void DrawHint(Rect rect, GuideIdentity identity);
    bool Open(string article, string anchor, GuideContext? context);
    void BeginEvent();
}
```

The runtime owns `IGuideHost? GuideApi.Host { get; set; }`. The first three interface methods implement the interaction, hint, and open behavior described above. `void GuideApi.BeginEvent()` forwards the runtime input event to the host, which handles gesture bookkeeping.

The runtime also calls these public dispatch methods. They notify subscribers and hooks. They do not themselves open, navigate, change, or close a reader.

```csharp
void RaiseGuideOpened(string articleId, GuideContext? context);
void RaiseArticleNavigated(string articleId, string anchor, GuideContext? context);
void RaiseContextChanged(GuideContext? newContext);
void RaiseGuideClosed();
```
