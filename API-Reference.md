# RimGuide API reference

For RimWorld 1.7 mod authors using `RimGuide.Api.dll`, namespace `RimGuide`. The current API major version is **1**. The API lets a mod attach contextual help to its UI, open articles directly, and supply content to the reader. The guide files can ship with the mod or in a separate help pack.

- [Optional integration](#optional-integration)
- [Bind a control to an article](#bind-a-control-to-an-article)
- [Context and dynamic articles](#context-and-dynamic-articles)
- [Opening guides and drawing controls](#opening-guides-and-drawing-controls)
- [Values, conditions, and read accessors](#values-conditions-and-read-accessors)
- [Def collections and resolvers](#def-collections-and-resolvers)
- [Custom cards and assets](#custom-cards-and-assets)
- [Lifecycle notifications](#lifecycle-notifications)
- [Runtime-facing members](#runtime-facing-members)

## Optional integration

Use this approach if your mod should load and work without RimGuide. The host mod references RimWorld and Unity only. It discovers RimGuide by name after startup, when the settings control first draws. The bridge caches the exact signatures it needs and falls back to the same native button if RimGuide is missing, inactive, or incompatible.

<!-- example: optional-bridge -->
```csharp
using System;
using System.Reflection;
using UnityEngine;
using Verse;

internal static class OptionalRimGuide
{
    private sealed record Api(MethodInfo BeginScope, MethodInfo Handle, MethodInfo DrawHint);
    private static readonly Lazy<Api?> ApiMethods = new(FindApi);

    private static Api? FindApi()
    {
        if (!ModsConfig.IsActive("nuanki.rimguide"))
            return null;

        return Resolve(GenTypes.GetTypeInAnyAssembly("RimGuide.GuideApi"),
            GenTypes.GetTypeInAnyAssembly("RimGuide.GuideContext"));
    }

    // Keeping discovery separate also lets this contract be checked offline.
    internal static bool Supports(Type? api, Type? context) => Resolve(api, context) != null;

    private static Api? Resolve(Type? api, Type? context)
    {
        var version = api?.GetField("ApiVersion", BindingFlags.Public | BindingFlags.Static);
        if (api == null || context == null || version is not { IsLiteral: true } ||
            version.GetRawConstantValue() is not 1)
            return null;

        const BindingFlags flags = BindingFlags.Public | BindingFlags.Static;
        MethodInfo? scope = api.GetMethod("BeginScope", flags, new[] { typeof(string), typeof(string) });
        MethodInfo? handle = api.GetMethod("Handle", flags, new[] { typeof(Rect), typeof(string), context });
        MethodInfo? hint = api.GetMethod("DrawHint", flags, new[] { typeof(Rect), typeof(string) });

        return scope?.ReturnType == typeof(IDisposable) && handle?.ReturnType == typeof(bool) &&
            hint?.ReturnType == typeof(void)
            ? new Api(scope, handle, hint)
            : null;
    }

    internal static bool DrawReset(Rect rect)
    {
        var api = ApiMethods.Value;
        if (api == null)
            return Widgets.ButtonText(rect, "Reset");

        using var scope = (IDisposable?)api.BeginScope.Invoke(null, new object[] { "example.mymod", "Settings" });
        bool owned = api.Handle.Invoke(null, new object?[] { rect, "Reset", null }) is true;
        bool clicked = Widgets.ButtonText(rect, "Reset");
        api.DrawHint.Invoke(null, new object[] { rect, "Reset" });
        return clicked && !owned;
    }
}
```

Call `OptionalRimGuide.DrawReset(rect)` in your normal window drawing code and run the reset only if it returns `true`. The compatibility check covers discovery and signatures. The example lets errors during invocation surface for debugging. Keep RimGuide types out of the host mod's compiled signatures, fields, and initializers. Checking `GuideApi.Available` requires the API assembly to already be loadable.

Put the guide below `1.7/Mods/RimGuide/Defs/Guide.xml`. Merge this pattern into your mod's existing `LoadFolders.xml`, preserving its other entries.

<!-- example: conditional-folders -->
```xml
<loadFolders>
  <v1.7>
    <li>1.7</li>
    <li IfModActive="nuanki.rimguide">1.7/Mods/RimGuide</li>
  </v1.7>
</loadFolders>
```

If RimGuide is a **required** dependency of your mod, you can instead declare `nuanki.rimguide` as a mod dependency and reference its `RimGuide.Api.dll` at build time with copy-local disabled. Keep RimGuide and its assemblies in the separate RimGuide installation in either setup. See the [license](https://github.com/NuanKi/RimGuide-Public/blob/main/LICENSE).

## Bind a control to an article

The direct-reference equivalent of the optional bridge uses the same identifiers. Call this method during normal UI drawing and handle its return value as you would a native button.

<!-- example: direct-control -->
```csharp
using RimGuide;
using UnityEngine;

internal static class SettingsHelp
{
    internal static bool DrawReset(Rect rect)
    {
        using var scope = GuideApi.BeginScope("example.mymod", "Settings");
        return GuideApi.Button(rect, "Reset", "Reset");
    }
}
```

<!-- example: control-defs -->
```xml
<Defs>
  <RimGuide.GuideArticleDef>
    <defName>Example_ResetHelp</defName>
    <label>Reset settings</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <body><![CDATA[# Reset settings

## What changes

Reset restores this mod's settings to their defaults.
]]></body>
  </RimGuide.GuideArticleDef>
  <RimGuide.GuideBindingDef>
    <defName>Example_ResetBinding</defName>
    <targetPackage>example.mymod</targetPackage>
    <surface>Settings</surface>
    <control>Reset</control>
    <article>Example_ResetHelp</article>
    <anchor>what-changes</anchor>
    <kind>Explicit</kind>
    <priority>0</priority>
  </RimGuide.GuideBindingDef>
</Defs>
```

- The package ID matches without regard to case. Surface and control IDs must match exactly. Keep them stable and independent of translated labels.
- The binding's article must be available in the target mod's scope. Multiple matches sort by binding kind (`Explicit`, `Semantic`, `Captured`), then higher priority, later source load order, and ordinal binding ID. Duplicate article-and-anchor destinations collapse. The first match opens.
- Omit `anchor` to open at the start. The example heading produces `what-changes`. Set targetPackages on the book to scope its articles to a mod, or set it on an article to override the book targets.
- An unmatched control continues to behave normally. For a custom widget, call `Handle` first, draw the widget on every normal UI pass, and call `DrawHint` afterward in the same scope. Gate the widget's action on `!owned`, or preserve its previous edited value if the help gesture owns input. Skipping the draw can make controls disappear during repaint.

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

For example, pass `new GuideContext(values: new Dictionary<string, string> { ["profile"] = "Default" }, target: buildingDef)` as the last argument to a wrapper. A corresponding article can use this markup.

<!-- example: context-markup -->
```xml
<Value name="profile" fallback="No profile selected" />
<If name="has-target">
  <Value name="label" fallback="Unnamed building" />
  <Value name="description" fallback="Description unavailable" />
</If>
<Unless name="has-target">
  Select a building to see its details.
</Unless>
```

For a dynamic sidebar, register a named Def collection once. This example uses a building collection supplied by the host mod.

<!-- example: dynamic-source -->
```csharp
using System;
using System.Collections.Generic;
using RimGuide;
using Verse;

internal static class BuildingGuide
{
    internal static void Register(Func<IEnumerable<Def>> currentBuildings) =>
        GuideApi.RegisterDefSource("Example_Buildings", currentBuildings);

    internal static void CatalogChanged() => GuideApi.InvalidateContent();
}
```

<!-- example: dynamic-defs -->
```xml
<Defs>
  <RimGuide.GuideArticleDef>
    <defName>Example_BuildingHelp</defName>
    <label>Buildings</label>
    <targetPackages><li>example.mymod</li></targetPackages>
    <tags><li>folder-defs:Example_Buildings</li></tags>
    <body><![CDATA[# <Value name="label" fallback="Select a building" />

<Value name="description" fallback="Choose a building in the sidebar." />
]]></body>
  </RimGuide.GuideArticleDef>
</Defs>
```

Use the `folder-defs:` tag to populate the sidebar and the dynamic first heading to use the article as an item template. The selected Def becomes the context target. If a Def-specific article named `Example_BuildingHelp_<defName>` exists, the contextual open can resolve to that article instead. Call `InvalidateContent()` after changing the backing collection or live data. Keep the collection callback fast and bounded.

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

The record's positional properties describe an asset ID, display label, owner package, logical path, kind, optional Def identity, source, and loaded state. Supply stable IDs and metadata from `Enumerate()`. The authoring catalog stamps the source ID when it rebuilds. `TryLoad` receives the asset ID and should provide a texture on success or null on failure. The runtime can cache loaded textures and misses, so use stable assets and register before they are first requested.

```xml
<Image package="example.mymod" path="Guide/Solar" source="example.mymod.assets" asset="solar" alt="Solar panel" />
```

- `void RegisterAssetSource(IGuideAssetSource source)` adds a source by case-sensitive ID. A duplicate throws `InvalidOperationException`. Registration does not invalidate content or rebuild the catalog, and there is no public removal method.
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
