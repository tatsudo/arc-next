# Can a closed Saved tab come back Unloaded without loading its page first?

Research for [#4](https://github.com/tatsudo/arc-next/issues/4). Terms as in `GLOSSARY.md`.

Chromium source is cited from the GitHub mirror at commit
[`496c57f`](https://github.com/chromium/chromium/tree/496c57fb19ef3099e82f36ce8e491f22fc6533fd)
(main of 2026-12-08, Chrome 161.0.8209). Links below use the short prefix `CR` for
`https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd`.

## Answer

Not fully. An extension cannot create a tab that is already discarded, and a tab discarded
before its first navigation commits loses its URL. The earliest point that works is the
**commit of the main-frame navigation**: at that moment the server has answered and the renderer
has started on the document, but the page has not finished loading. Discarding there instead of
"2 s after `complete`" removes most of the load, but not all of it.

What the strip shows after an extension discard: the title and favicon that the tab had at the
moment of the discard (the URL as title if `<title>` had not arrived yet; the icon from Chrome's
favicon database if that lookup had returned, otherwise the default globe), and **no discard
indicator**, because Chrome draws the discard ring only for Memory Saver discards.

## Findings

### 1. No API creates a discarded tab

- `tabs.create` `createProperties` are `windowId`, `index`, `url`, `active`, `selected`,
  `pinned`, `openerTabId`, `splitWithTabId`. There is no `discarded` or lazy-load option.
  ([CR/chrome/common/extensions/api/tabs.json#L367-L412](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/common/extensions/api/tabs.json#L367-L412);
  [developer.chrome.com tabs reference](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-create))
- `tabs.update` does not accept `discarded` either; `discarded` exists only on the `Tab` object
  and as a `tabs.query` / `onUpdated` field. The only way to discard is `tabs.discard`.
  ([tabs.json `discard`, L1107-L1132](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/common/extensions/api/tabs.json#L1107-L1132))
- The same question was asked on chromium-extensions in 2020 ("Discard newly created tabs"); the
  thread reports that discarding right after `tabs.create` left a tab that did not load when
  clicked, and nobody offered a working create-discarded path.
  ([thread](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/ZJC57lecjek/m/CWTXw3X8CgAJ))
- Chrome has the wanted behaviour internally but does not expose it: shared tab groups open a
  background tab, discard it with `DiscardTabByExtension`, keep the URL aside, and call
  `TabUIHelper::SetPendingNavigationState(url, title)`, which makes the strip show a saved title
  and the favicon from the favicon database without any navigation.
  ([CR/chrome/browser/ui/tabs/saved_tab_groups/saved_tab_group_web_contents_listener.cc#L163-L176](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/ui/tabs/saved_tab_groups/saved_tab_group_web_contents_listener.cc#L163-L176);
  [CR/chrome/browser/ui/tab_ui_helper.cc#L349-L364](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/ui/tab_ui_helper.cc#L349-L364))

### 2. `tabs.discard` on a loading tab

`tabs.discard(tabId)` goes `TabsDiscardFunction::Run` -> `TabListBridge::DiscardTab` ->
`TabLifecycleUnitExternal::DiscardTab(EXTERNAL)` -> `TabLifecycleUnit::Discard`.
([CR/chrome/browser/extensions/api/tabs/tabs_api.cc#L3170-L3242](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/extensions/api/tabs/tabs_api.cc#L3170-L3242);
[CR/chrome/browser/ui/tabs/tab_list_bridge.cc#L205-L220](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/ui/tabs/tab_list_bridge.cc#L205-L220))

`Discard` refuses only when the tab is not in a tab strip or is already discarded (or the
"Disable Tab Discarding" experiment blocks the reason). It does **not** check the loading state.
([CR/chrome/browser/resource_coordinator/tab_lifecycle_unit.cc#L360-L419](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/resource_coordinator/tab_lifecycle_unit.cc#L360-L419))
So a loading tab is accepted. What happens next depends on which of two discard implementations
the browser runs:

**a) Replace the WebContents (default on desktop in source).** `FinishDiscard` builds an empty
WebContents and copies the old navigation history into it with `CopyStateFrom`, "to continue to
display the correct title/favicon", then swaps it into the strip.
([tab_lifecycle_unit.cc#L270-L335](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/resource_coordinator/tab_lifecycle_unit.cc#L270-L335))
`CopyStateFrom` copies committed entries only (`InsertEntriesFrom`) and restores to the source's
last committed index; the pending entry is not carried over.
([CR/content/browser/renderer_host/navigation_controller_impl.cc#L3235-L3256](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/content/browser/renderer_host/navigation_controller_impl.cc#L3235-L3256),
[#L5550-L5566](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/content/browser/renderer_host/navigation_controller_impl.cc#L5550-L5566))
Consequences:

- Discarded **before** commit: only the blank initial entry exists, so the discarded tab has no
  URL to come back to. This matches the 2020 thread. (Inference from source; confirm on the
  harness.)
- Discarded **after** commit: the committed entry with its URL, its title so far and its
  favicon so far is kept, and the tab reloads that URL on activation.
- The tab gets a new WebContents, which is why arc-next sees a new id through
  `tabs.onReplaced`.

**b) Discard in place, `kWebContentsDiscard`.** The WebContents is kept and only its frames are
discarded; the controller is marked "needs reload".
([tab_lifecycle_unit.cc#L337-L358](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/resource_coordinator/tab_lifecycle_unit.cc#L337-L358);
[CR/content/browser/renderer_host/frame_tree.cc#L1263-L1285](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/content/browser/renderer_host/frame_tree.cc#L1263-L1285))
`FrameTree::Discard` **ignores** the request when a speculative frame has a navigation waiting
to commit ("allow the navigation to complete as normal"), and the header says Discard "can fail
if attempted on a WebContents with a speculative RFH that has a navigation waiting to commit".
([CR/content/public/browser/web_contents.h#L855-L864](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/content/public/browser/web_contents.h#L855-L864))
The lifecycle unit still marks itself discarded in that case, so a discard during the
pre-commit window has an unclear outcome. The tab id does not change on this path (same
WebContents).

- The flag was added in Aug 2024 (`beb3d17d7e`, "[discard] Add WebContentsDiscard content
  feature flag"; `f127e330d1` wires it into TabLifecycleUnit, Sep 2024, about Chrome 130).
- It is disabled by default on desktop and enabled on Android
  ([CR/content/public/common/content_features.cc#L398-L405](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/content/public/common/content_features.cc#L398-L405)),
  but has a field trial for Linux, Mac and Windows
  ([CR/testing/variations/fieldtrial_testing_config.json#L21661](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/testing/variations/fieldtrial_testing_config.json#L21661)).
  So a given desktop user may be on either path; code must handle both (arc-next already
  carries locks over `onReplaced`, and simply sees no `onReplaced` on path b).

### 3. When "commit" is visible to the extension

- `Tab.url` is the last committed URL; `Tab.pendingUrl` is the pending entry's URL, present
  only before commit.
  ([CR/chrome/browser/extensions/extension_tab_util.cc#L453-L470](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/extensions/extension_tab_util.cc#L453-L470))
- `tabs.onUpdated` fires with `status` on `NavigationEntryCommitted` (status is still
  `loading`), then again with `status: 'complete'` on the first `DidStopLoading`; title and
  favicon changes fire separately (`TitleWasSet`, `FaviconUrlUpdated`).
  ([CR/chrome/browser/extensions/api/tabs/tabs_event_router.cc#L140-L180](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/extensions/api/tabs/tabs_event_router.cc#L140-L180),
  [#L690-L700](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/extensions/api/tabs/tabs_event_router.cc#L690-L700))

So "committed" reads as: an `onUpdated` call where `tab.url` is the Saved tab's URL and
`tab.pendingUrl` is absent. A redirect changes `tab.url`; compare loosely or accept any
committed web URL.

### 4. What the strip shows for a discarded tab

- **Title**: `TabUIHelper::GetTitle` uses `WebContents::GetTitle`, which is the entry's
  `GetTitleForDisplay`: the page title if one was set, else the formatted URL (host and path,
  `https://` and `www.` dropped).
  ([CR/chrome/browser/ui/tab_ui_helper.cc#L151-L166](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/ui/tab_ui_helper.cc#L151-L166);
  [CR/content/browser/renderer_host/navigation_entry_impl.cc#L666-L688](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/content/browser/renderer_host/navigation_entry_impl.cc#L666-L688))
  The `<title>` arrives only once the renderer parses the head, after commit.
- **Favicon**: the entry's favicon. Right at commit, `ContentFaviconDriver::DidFinishNavigation`
  starts `FetchFavicon`, which first asks the favicon database for the page URL
  (`GetFaviconForPageURL`) in parallel with the page's own `<link rel=icon>`. A Saved tab was
  visited before, so the database usually has its icon, but the answer is asynchronous: a
  discard at the very moment of commit can beat it and leave the default globe (path a copies
  the entry as it is at discard time).
  ([CR/components/favicon/content/content_favicon_driver.cc#L240-L280](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/components/favicon/content/content_favicon_driver.cc#L240-L280);
  [CR/components/favicon/core/favicon_handler.cc#L195-L227](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/components/favicon/core/favicon_handler.cc#L195-L227))
- **Discard indicator**: `ShouldShowDiscardStatus` is true only for discard reasons `PROACTIVE`
  (Memory Saver) and `SUGGESTED`. `tabs.discard` uses `EXTERNAL`, so an extension-discarded tab
  shows no ring and looks like any background tab; the API still reports `discarded: true` and
  `status: 'unloaded'`.
  ([CR/chrome/browser/ui/tab_ui_helper.cc#L451-L466](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/ui/tab_ui_helper.cc#L451-L466);
  [CR/chrome/browser/extensions/extension_tab_util.cc#L1291-L1304](https://github.com/chromium/chromium/blob/496c57fb19ef3099e82f36ce8e491f22fc6533fd/chrome/browser/extensions/extension_tab_util.cc#L1291-L1304))

### 5. Versions

- `tabs.discard`, `Tab.discarded`, `Tab.autoDiscardable`: Chrome 54+. `tabs.discard` resolves
  with the discarded tab since Chrome 88. `Tab.pendingUrl`: Chrome 79+. `status: 'unloaded'` is
  in the `TabStatus` enum of current Chrome.
  ([developer.chrome.com tabs reference](https://developer.chrome.com/docs/extensions/reference/api/tabs))
- No `create discarded` path exists in any version up to Chrome 161 (source at the commit above).
- Path b (in-place discard, same tab id, discard ignored while a navigation waits to commit)
  exists from about Chrome 130 behind `WebContentsDiscard`, off by default on desktop and
  field-trialled; path a (new WebContents, `onReplaced`, uncommitted URL lost) is the default
  before and since.
- The extension discard showing no ring holds for the current source; the ring itself is a
  Memory Saver feature of recent Chrome.

## Recommended mechanism

Keep `tabs.create({ url, active: false, ... })` and discard **on commit** rather than 2 s after
`complete`:

1. On `onUpdated` for a tab in `drowsy`, when `tab.url` is a committed web URL and
   `tab.pendingUrl` is unset, the page is committed.
2. From that point, discard on the first of: `changeInfo.favIconUrl` (the icon is in the entry,
   usually from the favicon database), `changeInfo.status === 'complete'`, or a short timeout
   (a few hundred ms) after commit. Waiting for the icon is what keeps the strip from showing
   a globe; the title may still be the URL when the icon comes from the database first.
3. Never call `tabs.discard` before commit: on the default path the tab loses its URL.

Rejected alternatives:

- A placeholder extension page (`park.html?url=...`) that is created and discarded, then
  redirects on activation. It avoids loading the site but the tab's URL becomes the extension
  page, which breaks the lock-by-URL model in `background.js` and what the user sees in the
  strip.
- `sessions.restore` of the recently closed entry: restores a loaded tab, not a discarded one.
- Chrome's own pending-navigation state (section 1): internal, no extension API.

## To measure on the test harness

1. Discard before commit (on `onCreated`, and on the first `onUpdated` with only `pendingUrl`):
   confirm the URL is lost on path a, and see what path b does.
2. Discard at commit: time from `tabs.create` to commit, to `favIconUrl`, to `title`, to
   `complete` for typical Saved tab sites; how much network and CPU the early discard saves.
3. What the strip shows after a commit-time discard: title (real or URL) and favicon (site icon
   or globe), with and without waiting for `favIconUrl`.
4. Both discard paths: run Chrome with `--enable-features=WebContentsDiscard` and
   `--disable-features=WebContentsDiscard`; check the tab id (same or `onReplaced`), that the
   lock and `homes` entry follow it, and that the group membership and index survive.
5. Activation after the discard loads the Saved tab's URL.
6. Whether `status: 'complete'` still fires for a tab discarded mid-load, so `drowsy` does not
   leak ids.
