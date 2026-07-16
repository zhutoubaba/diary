## 1. Database Setup & Initialization

- [x] 1.1 Import `@libsql/client/web` via CDN and initialize the Turso database client in `index.html`
- [x] 1.2 Write database auto-initialization queries (`CREATE TABLE IF NOT EXISTS`) for `diary_entries` and `entry_attachments`

## 2. Optimized Data Loading Strategy

- [x] 2.1 Refactor initial loading to fetch only date, title, and summary columns for the current system date's month
- [x] 2.2 Implement on-demand SQL query to retrieve the full `content` and related attachments when a specific date is selected
- [x] 2.3 Update calendar navigation (month prev/next) and infinite scroll vertical rail to fetch data month-by-month on-demand

## 3. UI/UX Separation (View vs. Edit Modes)

- [x] 3.1 Refactor the main content panel to render a static, beautiful HTML view in View Mode and a rich editor in Edit Mode
- [x] 3.2 Add a sticky "Edit Entry", "Save Changes", and "Cancel" control bar
- [x] 3.3 Manage unsaved edits strictly in component state, with dirty checks that prevent date navigation or mode toggles without confirmation if unsaved changes exist

## 4. Rich Text WYSIWYG Editor

- [x] 4.1 Implement a custom styled `contenteditable` container with formatting toolbar (Bold, Italic, Bullet list, etc.)
- [x] 4.2 Support file upload selection and drag-and-drop of images directly into the `contenteditable` editing workspace

## 5. Client-Side Image Compression

- [x] 5.1 Implement a canvas-based compression utility to scale down images to a maximum width of 1200px and compress to WebP format
- [x] 5.2 Store image base64 strings and temporary blob preview URLs in-memory, mapping them to temporary attachment IDs

## 6. Manual Save & Relationship Persistence

- [x] 6.1 Implement the manual persistence logic to insert/update `diary_entries` and write/prune attachments in `entry_attachments` inside a database transaction or sequential query pipeline
- [x] 6.2 Update calendar dots and sidebar state immediately upon successful save database response
