# Lifecycle and Troubleshooting

Listen to reader events and diagnose a missing article or stale value.

## Lifecycle notifications

Subscribe to events on `GuideApi` or register an [`IGuideLifecycleHook`](https://github.com/NuanKi/RimGuide-Public/blob/main/Source/RimGuide.Api/GuideHooksApi.cs). Each interface callback has a default no-op implementation.

| Event | Interface callback | Current trigger |
| --- | --- | --- |
| `event Action<string, GuideContext?>? GuideOpened` | `void OnGuideOpened(string articleId, GuideContext? context)` | A reader is constructed with a starting article, after its initial navigation. Opening the empty library does not raise it. |
| `event Action<string, string, GuideContext?>? ArticleNavigated` | `void OnArticleNavigated(string articleId, string anchor, GuideContext? context)` | Successful article navigation through the reader's normal navigation method. Back and Forward restore history separately. |
| `event Action<GuideContext?>? ContextChanged` | `void OnContextChanged(GuideContext? newContext)` | The item switcher changes the current context. It is not a notification for every context assignment. |
| `event Action? GuideClosed` | `void OnGuideClosed()` | The reader closes. |

`void RegisterLifecycleHook(IGuideLifecycleHook hook)` adds a hook once. `bool UnregisterLifecycleHook(IGuideLifecycleHook hook)` returns whether the hook was removed. Unsubscribe from events or unregister hooks when the receiver is no longer needed. The dispatcher invokes event delegates first, without per-subscriber exception isolation. It catches and logs exceptions from individual interface callbacks. Keep both kinds of listeners fast and exception-safe.

### Example: observe navigation

```csharp
GuideApi.ArticleNavigated += OnArticleNavigated;
// When the receiver is no longer needed:
GuideApi.ArticleNavigated -= OnArticleNavigated;

static void OnArticleNavigated(string article, string anchor, GuideContext? context)
{
    Verse.Log.Message($"RimGuide opened {article}");
}
```

### Common problems

| Symptom | Check |
| --- | --- |
| Ctrl-click does nothing | Verify the help modifier, active guide XML, matching package, exact surface and control IDs, and a loaded article in the correct scope. |
| The ordinary control activates too | Gate the normal action on the result of `Handle`, and keep drawing the native control. |
| The page shows a fallback | Check the provider ID, context key or target, and whether the weakly held object is still alive. |
| An item catalog is stale | Call `InvalidateContent()` after changing the data that your collection supplies. |
| The mod fails to load without RimGuide | Remove hard API references from the optional host assembly and conditionally load XML that uses RimGuide Def types. |

### Register an observer

```csharp
using RimGuide;
using Verse;

internal sealed class ExampleGuideObserver : IGuideLifecycleHook
{
    public void OnArticleNavigated(string articleId, string anchor, GuideContext? context)
    {
        if (articleId.StartsWith("Example_"))
            Log.Message($"Guide article: {articleId}");
    }
}
```

Register the instance with `GuideApi.RegisterLifecycleHook` and retain it so you can unregister the same instance later.

[Back to Wiki Home](https://github.com/NuanKi/RimGuide-Public/wiki) · [Complete API reference](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference)
