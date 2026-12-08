# Does Chrome load Saved tabs at startup, and can the extension keep them unloaded?

Research for [#5](https://github.com/tatsudo/arc-next/issues/5). Sources are Chromium `main` at commit
[`2e52426`](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a) (December 2026)
and the Chrome extension docs. Links below use `CR` for
`https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:`.

## Answer

- **"Continue where you left off" restores every tab, but loads only some of them.** Each window's active tab loads
  at once. The other restored tabs are created unloaded and handed to the Performance Manager's
  `BackgroundTabLoadingPolicy`, which loads at most 20 of them per browser session, 1 to 4 at a time. The rest stay
  unloaded (`tab.status === 'unloaded'`) until clicked.
- **Saved tabs get no special treatment.** Neither the restore order nor the loading policy looks at tab groups or
  their collapsed state, and the policy treats pinned tabs as normal tabs. A Saved tab in a collapsed Folder is as
  likely to load as any other background tab.
- **With session restore off, Folders do not come back and pinned tabs load in full.** Chrome reopens pinned tabs
  from a pref as ordinary background navigations, outside the 20-tab policy.
- **Memory Saver does not act at startup.** It discards hidden tabs only after 2, 4 or 6 hours hidden, depending on
  its mode.
- **The extension can keep Saved tabs unloaded, but only by winning a race.** `chrome.tabs.discard` on a restored
  tab that has not started loading swaps in an empty "discarded" WebContents and drops the tab from the policy's
  queue, so the load never starts. Chrome offers no setting or API to opt tabs out of restore loading, and the
  service worker starts in parallel with session restore, so tabs the policy reaches first load and are then
  discarded.

## 1. How session restore loads background tabs

`SessionRestoreImpl` creates the restored tabs and, once a window is done, sorts them and hands them to
`SessionRestoreDelegate::RestoreTabs`
([CR`chrome/browser/sessions/session_restore.cc;l=610-615`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/sessions/session_restore.cc;l=610-615)).
Only the selected tab of each window is shown and loaded during restore
([`session_restore.cc;l=1244-1253`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/sessions/session_restore.cc;l=1244-1253)).
The delegate passes every restored WebContents to `performance_manager::policies::ScheduleLoadForRestoredTabs`
([`session_restore_delegate.cc;l=83-104`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/sessions/session_restore_delegate.cc;l=83-104)),
which fetches the favicon for each deferred tab so it has an icon without loading
([`background_tab_loading_policy.cc;l=113-162`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/background_tab_loading_policy.cc;l=113-162)).

The older `chrome/browser/sessions/tab_loader.cc` (TabLoader) no longer exists on `main`; this policy replaced it.

### The limits

Defaults in
[`background_tab_loading_policy.h;l=341-385`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/background_tab_loading_policy.h;l=341-385),
applied in `ShouldLoad`
([`background_tab_loading_policy.cc;l=494-525`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/background_tab_loading_policy.cc;l=494-525)):

| Rule                                                          | Default                                                           |
| ------------------------------------------------------------- | ----------------------------------------------------------------- |
| Tabs always loaded, regardless of the checks below            | 4 (`kMinTabsToLoad`)                                              |
| Most tabs loaded per browser session, later restores included | 20 (`kMaxTabsToLoad`)                                             |
| Skip once free physical memory is below                       | 150 MB                                                            |
| Skip a tab whose visibility last changed more than            | 30 days ago                                                       |
| Stop the whole queue at memory pressure                       | moderate (`base::MemoryLimit` at or below the moderate threshold) |
| Loads in flight at once                                       | 1 per 2 CPU cores, clamped to 1-4                                 |

Tabs past a limit are dropped from the queue and stay unloaded. Field trials can retune these through
`kBackgroundTabLoadingPolicyTuning`, which is off by default
([`policy_features.cc;l=140-177`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/policy_features.cc;l=140-177)).
Waiting for the visible tab to finish loading first (`kDeferBackgroundTabLoadsWhileVisiblePageLoads`) is also off by
default ([`policy_features.cc;l=179-180`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/policy_features.cc;l=179-180)),
so background loads start as soon as every queued tab has been scored.

### The order

`SessionRestoreDelegate::RestoredTab::operator<` sorts internal pages last, then pinned, then apps, then by recency
([`session_restore_delegate.cc;l=66-81`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/sessions/session_restore_delegate.cc;l=66-81)).
The policy then re-sorts by its own score: 2 for a site that uses background communication (notifications, title or
favicon updates in the background), 1 for any other web page, 0 for `chrome://`, plus a recency bonus. Its comment
says "Apps and pinned tabs are simply treated as normal tabs"
([`background_tab_loading_policy.cc;l=608-631`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/background_tab_loading_policy.cc;l=608-631)).

### Collapsed groups

`RestoredTab` records the tab's group, but neither the sort nor the policy reads it, and the policy has no reference
to groups or collapsed state at all. A collapsed Folder's tabs are hidden like any other background tab and are
queued the same way.

## 2. Session restore off ("Open the New Tab page" or "Open specific pages")

Pinned tabs are kept in a separate pref (`PinnedTabCodec`) and returned only when the startup pref does not restore
the last session
([`startup_tab_provider.cc;l=247-255`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/ui/startup/startup_tab_provider.cc;l=247-255)).
They are opened with `Navigate()` as `kNewBackgroundTab`
([`startup_browser_creator_impl.cc;l=448-478`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/ui/startup/startup_browser_creator_impl.cc;l=448-478)):
a real navigation that loads at once, with no 20-tab cap. Tab groups are not part of that pref, so Folders are gone
and `restore()` in `background.js` reopens them with `chrome.tabs.create`, which also loads (the Tabs API has no way
to create a tab unloaded; see [`tabs.create`](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-create)).

## 3. Memory Saver

`MemorySaverModePolicy` starts a discard timer for every hidden tab, restored tabs included, of 6 hours
(conservative), 4 hours (medium) or 2 hours (aggressive)
([`memory_saver_mode_policy.cc;l=55-66, 221-232`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/memory_saver_mode_policy.cc;l=55-66)).
It does not stop restored tabs from loading; an open TODO there (crbug.com/41483135) asks for exactly that. So
Memory Saver cleans up hours later and has no effect on startup load.

## 4. Can the extension act before the tabs load?

### What a discard does to a queued tab

`chrome.tabs.discard` reaches `TabLifecycleUnit::Discard` with reason `EXTERNAL`
([`tabs_api.cc;l=3170-3209`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/extensions/api/tabs/tabs_api.cc;l=3170-3209),
[`tab_list_bridge.cc;l=205-220`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/ui/tabs/tab_list_bridge.cc;l=205-220)).
There is no check that the tab has loaded; only "not in a tab strip" and "already discarded" refuse
([`tab_lifecycle_unit.cc;l=360-420`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/resource_coordinator/tab_lifecycle_unit.cc;l=360-420)).
`EXTERNAL` is allowed even under the "Disable Tab Discarding" experiment (same file, l=53-65).

On desktop `kWebContentsDiscard` is off by default
([`content_features.cc;l=398-406`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:content/public/common/content_features.cc;l=398-406)),
so `FinishDiscard` builds a new empty WebContents with the same navigation history and swaps it in
([`tab_lifecycle_unit.cc;l=270-305`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/resource_coordinator/tab_lifecycle_unit.cc;l=270-305)).
The tab gets a new id (`tabs.onReplaced`) and its old page node is destroyed, which the loading policy records as
"closed before loading" and drops from its queue
([`background_tab_loading_policy.cc;l=341-345`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/policies/background_tab_loading_policy.cc;l=341-345)).
The tab keeps its title and favicon from the navigation entry and loads when clicked.

If a field trial turns `kWebContentsDiscard` on, the WebContents is kept and discarded in place
(`FinishDiscardAndPreserveWebContents`, l=339-358). The page node stays in the policy's queue, and the policy's
loader calls `LoadIfNecessary()` on it without checking the discarded state
([`page_loader.cc`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/performance_manager/mechanisms/page_loader.cc)).
Whether that reloads the discarded tab is not settled by reading; see "To measure".

### When the service worker runs

Startup background hosts, the extension's service worker included, are created when the profile's first browser
window is created (`ChromeProcessManagerDelegate::OnBrowserCreated` calls
`ProcessManager::MaybeCreateStartupBackgroundHosts`,
[`chrome_process_manager_delegate.cc;l=126-143`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:chrome/browser/extensions/chrome_process_manager_delegate.cc;l=126-143),
[`process_manager.cc;l=363-388`](https://source.chromium.org/chromium/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a:extensions/browser/process_manager.cc;l=363-388)).
That window is created by session restore itself, so the worker boots while tabs are still being restored and the
policy is scoring them. Nothing orders the two: on a fast machine with few tabs the first background loads can start
before the worker's first line runs. The worker cannot run before the browser window exists.

### What this means for `background.js`

The current design already takes the only route available: `napAll()` runs on the worker's first tick and `nap()`
runs from `sync()` on every `tabs.onCreated`, discarding pinned and Folder tabs while `settling`. Two corrections
follow from the sources:

- The comment above `known` says session restore "would load every one of them". It loads up to 20 background tabs,
  after the active one; beyond that Saved tabs already stay unloaded.
- `nap()` skips only `tab.discarded`. A restored tab the policy has not reached reports `status: 'unloaded'` and
  `discarded: false`, so it is discarded too. That is the wanted effect (it leaves the queue), not a wasted call.

## To measure on the test harness

1. **The race.** With "Continue where you left off", N Saved tabs in collapsed Folders (N = 5, 20, 40), and a
   throttled and an unthrottled CPU: how many Saved tabs reach `status: 'loading'` or fire network requests before
   `nap()` discards them. Compare the time the worker's first line runs with the first background load.
2. **Session restore off.** How many pinned tabs load fully before `nap()` lands, and the cost of `restore()`
   reopening lost Folders (each loads to `complete`, then is discarded 2 s later).
3. **`kWebContentsDiscard` on** (`--enable-features=WebContentsDiscard`): whether a tab discarded while queued is later
   loaded by the policy, and whether the tab id stays the same (no `onReplaced`).
4. **Memory pressure.** Confirm the 150 MB free-memory and moderate-pressure stops leave the remaining Saved tabs
   unloaded, so the extension's discards matter mostly on machines with plenty of RAM.
