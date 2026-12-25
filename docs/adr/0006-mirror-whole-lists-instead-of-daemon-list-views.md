# Mirror whole lists instead of the Daemon's list views

The App mirrors every list it shows (hub users, the Queue's Bundles and their files, a file list's current folder, favorite hubs) in full: it fetches every page with the plain paged GET (`…/{start}/{count}`) and keeps the list current from its item events, then sorts and filters it locally. The Daemon also offers list views (`hub_user_view`, `queue_bundle_view`, `filelist_view`, `search_view` and others, implemented by `ListViewController` but missing from the API blueprint): per-socket-session table models that sort, filter and page on the Daemon and push batched diffs of only the visible rows. The Web UI builds every table on them. The App doesn't, because filtering must keep working while the Connection is down, which a filter running on the Daemon can't do; a native SwiftUI `Table` wants the whole collection rather than a window of rows; and an undocumented API is a dependency the App can avoid. A Mac holds a big Hub's thousands of users without trouble.

## Considered Options

- **List views for the big tables**: rejected. The App would hold only the visible window, but tables would need `NSTableView` paging, every sort or filter would cost a round trip, and nothing would sort or filter while disconnected.

## Consequences

- Paged endpoints return a bare array with no total, and a `start` at or past the end of the list fails with "Invalid range" instead of returning an empty page, so fetching stops at a short page or at that error.
- Each item event arrives on its own, unbatched, so the App batches applying them itself.
- List views stay the fallback if a huge Hub proves too heavy to mirror; search results are decided separately, with the search Session.
