# Lifecycle and Troubleshooting

Observe navigation with the event or implement `IGuideLifecycleHook` if you prefer registering a receiver. Use one approach for the same callback.

### Example: observe navigation

```csharp
// Call Start and Stop at different points in your integration's lifetime.
static void Start() => GuideApi.ArticleNavigated += OnArticleNavigated;
static void Stop() => GuideApi.ArticleNavigated -= OnArticleNavigated;

static void OnArticleNavigated(string article, string anchor, GuideContext? context)
{
    Verse.Log.Message($"RimGuide opened {article}");
}
```

### Common problems

| Symptom | Check |
| --- | --- |
| Ctrl-click does nothing | Verify the help modifier, active guide XML, matching package, exact surface and control IDs, and a loaded article in the correct scope. |
| I want to attach help to a control | Enable Developer Mode, then use **Options → Mod Settings → RimGuide → Pick a control…**. See [the picker walkthrough](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#activate-the-in-game-picker). |
| The settings header opens a guide but the setting does nothing | The standard Mod Settings header can open the mod's overview. Individual XML Extensions settings need a binding for the specific control. |
| The picker can't find a control that used to work | Check the selected mod and try **F8** over the control. After a UI update, check capture diagnostics in Studio and recapture stale call sites. |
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

To check the callback, open an example article and look for its ID in the game log. See [which paths raise each event](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#lifecycle-notifications).
