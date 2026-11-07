# XML Hooks

Use the C# API when you own the UI and can give controls stable IDs directly. Use `GuideHookDef` to attach help to an existing drawing method without changing its source. RimGuide installs the hooks at runtime. They depend on the target mod’s methods and may need updates if those methods change.

- `targetPackage` is the active mod the hook targets.
- `surface` must match the guide binding exactly.
- `targetLabelControl` can map a recognized context label to a control ID when no text mapping matches.
- `requiredPackages` is the inherited RimGuide package filter. Use conditional load folders or RimWorld’s `MayRequire` to avoid loading RimGuide Def classes when RimGuide is absent.
- Hook methods use `Namespace.Type:Method`. Eligible overloads are discovered by reflection. Parameter selectors use exact names or zero-based indexes.
- A hook supplies a package, surface, and control ID. An active `GuideBindingDef` normally supplies the article. A region can also opt into the `book` fallback.

- [Context Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/Context-Hooks) — Use a context hook when the drawing method receives a subject you want to expose to the article. This example attaches help to the row rectangle and passes the selected building Def.
- [Control Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/Control-Hooks) — Use a control hook to assign a stable ID to a drawing method. Target a method specific to this control so other buttons do not pick up the same ID.
- [Text Matching](https://github.com/NuanKi/RimGuide-Public/wiki/Text-Matching) — Use text matching when a drawing method serves multiple controls. Give the text parameter name and map each relevant label to a distinct control ID.
- [Region Hooks](https://github.com/NuanKi/RimGuide-Public/wiki/Region-Hooks) — Use a region hook when you want a particular area of a drawn row to open help. This example makes only a 32-by-32 square at the top left of the row clickable.

These XML hooks are separate from [C# lifecycle hooks](https://github.com/NuanKi/RimGuide-Public/wiki/Lifecycle-and-Troubleshooting), which observe reader events.
