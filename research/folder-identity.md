# Recognising Folders after a restart without a title marker

Research for [#3](https://github.com/tatsudo/arc-next/issues/3). Question: after Chrome restarts, how can arc-next tell which tab groups are its Folders without the 🧲 prefix in the group title?

Chromium source is cited at commit [`2e52426`](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a) (main, 2026-12-08). Chrome docs were read on the same day.

## Answer

Chrome gives an extension nothing stable to hold on to: group ids and tab ids are new after every restart, a group exposes only `id`, `title`, `color`, `collapsed`, `windowId` and `shared`, and Chrome has no API to attach data to a tab or group. Chrome's own persistent group identity (the saved-group GUID) exists internally but is not exposed.

So a Folder must be recognised by what Chrome restores: the URLs of its tabs, plus its title and color. The recommended scheme keeps a record per Folder in `chrome.storage.local` (title, color, Saved tab URLs, and the group id it had last), trusts the group id while the browser session lasts, and after a restart matches live groups to records by their tab URLs, using title and color only to break ties. The extension already does half of this in `restore()` (background.js), which finds a group whose title Chrome failed to restore by its URLs.

## What Chrome keeps and exposes

1. **Group ids are new after a restart.** The docs say "Group IDs are unique within a browser session" ([tabGroups.TabGroup](https://developer.chrome.com/docs/extensions/reference/api/tabGroups#type-TabGroup)). In the source, session restore gives every restored group a fresh random id: `new_group_ids->emplace(*tab.group, tab_groups::TabGroupId::GenerateNew())` ([session_restore.cc:1193-1199](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/browser/sessions/session_restore.cc#1193)). The id an extension sees is a 31-bit hash of that token, `std::abs(static_cast<int>(base::PersistentHash(id.ToString())))` ([extension_tab_util.cc:739-742](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/browser/extensions/extension_tab_util.cc#739)). A stale id from the last session therefore points at no live group, except by a negligible hash collision.
2. **Within a session the id is stable**, including across a reload or update of the extension: the id comes from the browser's group token, not from the extension.
3. **Tab ids are new after a restart too:** "Tab IDs are unique within a browser session" ([tabs.Tab.id](https://developer.chrome.com/docs/extensions/reference/api/tabs#type-Tab)). `tabs.Tab.sessionId` only identifies entries returned by the sessions API (recently closed or foreign tabs), not open tabs.
4. **A group exposes six fields and no custom data.** `CreateTabGroupObject` fills `id`, `collapsed`, `color`, `title`, `windowId`, `shared` and nothing else ([extension_tab_util.cc:901-913](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/browser/extensions/extension_tab_util.cc#901); schema in [tab_groups.json](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/common/extensions/api/tab_groups.json)). `color` is one of nine values, so it cannot identify a group alone.
5. **Session restore brings back title, color and collapsed state** with the tabs: `RestoreTabGroupMetadata` applies the saved visual data to the newly id'd group ([session_restore.cc:1302-1332](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/browser/sessions/session_restore.cc#1302)). It runs after the tabs are added (step 7 at [session_restore.cc:984-987](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/browser/sessions/session_restore.cc#984)), which matches what background.js already observes: tabs can show up in a group before the group has its name.
6. **Chrome's persistent group identity is internal.** A restored group carries a `saved_guid` linking it to Chrome's saved tab groups ([session_restore.cc:1320-1327](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/browser/sessions/session_restore.cc#1320)), but no extension API returns it (point 4). WECG [#715](https://github.com/w3c/webextensions/issues/715) asks for access to saved (pinned) groups and is still open.
7. **Chrome has no per-tab or per-group storage that survives a restart.** `chrome.sessions` has only `getRecentlyClosed`, `getDevices`, `restore` and `onChanged` ([sessions docs](https://developer.chrome.com/docs/extensions/reference/api/sessions), [sessions.json](https://chromium.googlesource.com/chromium/src/+/2e52426789e6df1615511ded94c84aa668698b3a/chrome/common/extensions/api/sessions.json)). Firefox's [`sessions.setTabValue`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/sessions/setTabValue), which would solve this for tabs, does not exist in Chrome.
8. **`storage.session` does not survive a restart, nor an extension reload or update:** "The storage is cleared if the extension is disabled, reloaded, updated, and when the browser restarts" ([storage docs](https://developer.chrome.com/docs/extensions/reference/api/storage#storage_areas)). `storage.local` survives both and is cleared only when the extension is removed.

## Options

Each is judged against the cases from the ticket: a renamed group, two groups with the same name, a group the user made by hand, and a session restored after a crash.

### A. Title marker (today)

The 🧲 prefix survives every restart because the title does (point 5). Renamed: works as long as the marker stays. Same name: irrelevant. Hand-made group: recognised only if the user adds the marker, which is the intended way to opt in. Crash: the title can arrive after the tabs, so a short wait or URL fallback is needed (the current code has both). It works, but it is the thing the map has decided to drop: "A Folder's title holds only the user's name for it."

### B. Invisible marker in the title

A zero-width character (for example U+200B) in place of 🧲 would survive like A and stay out of sight. It breaks the same decision in spirit, is shown to other extensions and to other devices through Chrome's group sync, and is lost when the user selects the whole title and types a new one. Whether Chrome's title editor or sync keeps such characters is not documented; it would need a harness check before anyone relies on it. Not recommended.

### C. Title alone, with Folder names in `storage.local`

Renamed: fine within a session if renames are tracked by group id on `tabGroups.onUpdated`; a rename is not possible while the extension is not running, so restarts are safe too. Same name: two groups called "Work" cannot be told apart. Hand-made group: a user group that happens to share a Folder's name is taken for the Folder. Crash: a group restored without its title (point 5) is not recognised until the title arrives. Too weak on its own.

### D. Color or position

Nine colors, and the user moves groups and windows freely; `windowId` also changes across restarts. Useful only as a tie-breaker.

### E. `chrome.sessions` or Chrome's saved-group GUID

Not available to Chrome extensions (points 6 and 7).

### F. Group id stored in `storage.local`

Correct for the whole browser session, across service worker suspension and extension reload or update (point 2), and wrong after every restart (point 1). Useful as the fast path, never as the only key.

### G. Tab URL fingerprint in `storage.local` (recommended, combined with F)

A Folder record holds the Folder's title, color, the URLs of its Saved tabs in order, and the group id it had last. Recognition then works in two steps:

1. **During a session:** a group is a Folder if its id is in the records. Rename, recolor, move and adding or removing Saved tabs are written to the record as they happen (`tabGroups.onUpdated`, `tabs.onUpdated` with `groupId`), so the record stays current.
2. **When an id is unknown** (browser start, an extension start whose stored ids point at no live group, or `tabGroups.onCreated` for a group Chrome reopened from its saved groups): match each unclaimed live group to an unclaimed record by the overlap of its tab URLs with the record's Saved tab URLs, comparing by exact URL first and by host second (as `assign()` in lib.js already does for pinned tabs). Accept a match only above a threshold (for example, at least half of the record's URLs and at least one exact URL), assign one-to-one with the best score first, and break ties by equal title, then color. Then write the new id into the record.

Failure cases:

- **Renamed group:** handled. The title is not the key; a rename updates the record.
- **Two groups with the same name:** handled when their URLs differ. Two Folders with the same name and the same URLs are interchangeable, so a swap costs nothing.
- **A group the user made by hand:** not recognised unless it holds enough of one Folder's Saved tab URLs. It can be misidentified when the user groups copies of a Folder's tabs while that Folder is absent (closed, or not restored); the threshold and the one-to-one assignment limit this to that case.
- **Session restored after a crash:** handled. Chrome restores the last session file, and the records are written on each change, so they match unless the crash came between a change and its write. Tabs that arrive before their group's title are matched by URL, as `restore()` does today. If the user declines the crash restore, no group matches and the extension rebuilds the missing Folders from the records, as `restore()` does today.
- **Saved tab URL drift:** a Saved tab the user navigated elsewhere restores with the new URL. The host fallback covers navigation within a site; a Folder whose tabs all left their saved sites drops below the threshold and is treated as missing, so it would be rebuilt as a copy next to the drifted group. Keeping the record's URLs and the tabs in step (the reset to the saved address that the map lists as open) shrinks this case.
- **Chrome reopens a saved group, or a group arrives from another device through sync:** it has the Folder's title and URLs and is matched to the record. This is wanted when the Folder is missing; when the Folder is already open, the record is claimed and the copy stays an ordinary group.

## Not checked

- How Chrome's saved tab groups (on by default in current Chrome) behave when the extension closes or creates a Folder: whether `restore()` creating a new group leaves a duplicate in Chrome's saved groups. This belongs on the test harness from #2.
- Whether a zero-width character survives Chrome's title editor and sync (option B only).
