# Read Guides in RimWorld

Hold the help modifier and click a supported control to open its article. The default modifier is **Ctrl**. RimGuide settings let you choose **Alt** and control hints and pausing.

To browse without a control, use **Options → Mod Settings → RimGuide → Open guide browser**. You can assign **open guide browser** under **RimGuide** in RimWorld's keyboard settings. It has no default key. Choose a guide or **All guides** from the top dropdown. Expand a folder to see its entries. **Back** and **Forward** move through the reader’s navigation history.

## Open a setting

When an integration can identify a specific setting, **Open setting** appears near **Find in article**. It can be available from contextual help or when you select an item in the guide browser. In Controlled Rituals, selecting a ritual and choosing **Open setting** opens the mod's settings with that ritual in the search box.

General help pages may omit the button. The mod integration decides which settings can be opened from each article. [Settings destination API](https://github.com/NuanKi/RimGuide-Public/wiki/API-Reference#open-a-setting-from-a-guide)

## Search and save

- **Search guides** filters the sidebar in the current guide scope. Press **Ctrl+F** to focus it. Use plain **Tab** to switch between search and the sidebar. Use **Up/Down** to move the highlight and **Enter** to open that row or toggle its folder. From the search field, Enter opens the first result if you haven’t highlighted one.
- **Find in article** searches the open page. Press **Ctrl+G** to open or focus it. Press **Ctrl+Shift+G** or **Esc** to close the search bar. You can also toggle it with **Find in article** at the bottom of the reader. Use **Enter** or **Shift+Enter** in its field to jump between matches, or use the up and down arrow buttons. This search includes resolved dynamic text. A phrase split across rendered text segments and text painted by a custom drawer may not be found.
- **Save** on an article bookmarks the page. Use **Saved** for bookmarks and **Recent** for recently opened pages. On a dynamic page, the selected item is separate from the saved or recent page.
- **Alt+Left/Right** navigates back or forward. Some dynamic articles offer **Switch item** to change the item whose information the page displays.

If no help opens, check that the guide or mod supplying the binding is active and that you are using the modifier selected in RimGuide settings. **Show help highlights** only changes the visual cue. To create a new binding, [activate the Developer Mode picker](https://github.com/NuanKi/RimGuide-Public/wiki/Studio-Entries-and-Bindings#activate-the-in-game-picker).
