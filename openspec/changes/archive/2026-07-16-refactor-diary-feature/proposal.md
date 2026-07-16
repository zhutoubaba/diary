## Why

The current diary manager stores entries locally in mock state and auto-saves in real-time, which lacks persistence, database scalability, and robust content editing. This change introduces a persistent Turso database backend, a optimized data-loading model (same-month caching, on-demand loading, image attachment separating table), client-side image compression, and a rich WYSIWYG editor with explicit manual saving.

## What Changes

- **Database Persistence**: Integration with Turso database using standard SQL over HTTP via the libSQL client.
- **Optimized Schema**: Migration schema defining `diary_entries` (lean metadata and text summary) and `entry_attachments` (heavy image binary/base64 payloads) to prevent table-scan bloat.
- **On-Demand Loading**: Fetch only the metadata of entries for the current system date's month during initial load. Fetch full content and image attachments only when a specific entry is clicked.
- **Client-Side Compression**: Compress images to WebP/JPEG format (max 1200px width) before database storage.
- **WYSIWYG Editor**: Transition from a plain textarea to a rich WYSIWYG editor supporting drag-and-drop or file upload of images.
- **Manual Save Flow**: Replace auto-saving with an explicit, sticky "Save Changes" button, disabled unless the entry is dirty.
- **View vs. Edit Modes**: Clearly separate viewing a rendered entry from editing it. Unsaved edits reside strictly in local UI state.

## Capabilities

### New Capabilities

*None.*

### Modified Capabilities

- `diary-management-ui`: Update UI rendering, navigation, data loading, editor modes, and persistence layers to support Turso integration, WYSIWYG inputs, and explicit manual save transactions.

## Impact

- `index.html`: Refactored core logic and UI to connect to Turso DB, implement the new loading strategies, toggle Edit/View states, perform image compression, and support rich-text WYSIWYG capabilities.
- **Dependencies**: Remote import of `@libsql/client/web` (via ESM CDN) and potential icons or editors from CDNs.
