## Context

The current application is a client-side mockup diary manager (`index.html`) using mock state and auto-saving. To support true persistence and handle image attachments without performance degradation, we are integrating a Turso database via HTTP pipelines and designing a optimized loading strategy.

## Goals / Non-Goals

**Goals:**
- Connect client-side to a remote Turso database over HTTP.
- Create database schema to store entries and attachments separately to avoid table scan bloat.
- Load only same-month entries on startup and fetch full contents and attachments on-demand.
- Implement client-side image compression (WebP format).
- Create a WYSIWYG rich text editor with drag-and-drop and file upload of images.
- Separate UI into distinct View Mode and Edit Mode.
- Manage manual saving with a loading spinner and dirty state checking.

**Non-Goals:**
- Multi-user authentication (a single diary is assumed for the provided Turso credentials).
- Offline-first synchronizers (database access is online-only).

## Decisions

### 1. Database Connectivity (ESM client-side)
We will load `@libsql/client/web` directly using an ESM CDN (`https://esm.sh/@libsql/client/web`). 
- **Rationale**: Keeps the application lightweight and single-file, bypassing bundler complexity while retaining the official SDK interface.
- **Alternatives considered**: Writing a manual `fetch` wrapper. The official SDK is safer because it manages client state, transaction pipelines, and provides robust type/parameter escaping.

### 2. Schema and Relationship Design
```sql
CREATE TABLE IF NOT EXISTS diary_entries (
  id TEXT PRIMARY KEY,          -- UUID
  date TEXT UNIQUE NOT NULL,    -- YYYY-MM-DD
  title TEXT NOT NULL,
  summary TEXT NOT NULL,        -- Plain-text excerpt for fast listing
  content TEXT NOT NULL,        -- Rich HTML content
  created_at INTEGER NOT NULL   -- Unix timestamp
);

CREATE TABLE IF NOT EXISTS entry_attachments (
  id TEXT PRIMARY KEY,          -- UUID
  entry_id TEXT NOT NULL,       -- Foreign key pointing to diary_entries(id)
  mime_type TEXT NOT NULL,      -- e.g., image/webp
  data TEXT NOT NULL,           -- Compressed base64 string
  FOREIGN KEY (entry_id) REFERENCES diary_entries(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_entries_date ON diary_entries(date);
CREATE INDEX IF NOT EXISTS idx_entries_created ON diary_entries(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_attachments_entry ON entry_attachments(entry_id);
```
- **Rationale**: Isolating the base64 data to `entry_attachments` keeps queries on `diary_entries` extremely fast, allowing us to load calendar indicators and list summaries without downloading megabytes of image binary data.

### 3. Data Loading Lifecycle
- **Initial Load**: Query `SELECT id, date, title, summary, created_at FROM diary_entries WHERE date LIKE 'YYYY-MM-%'` based on the current system date's year and month.
- **On-Demand Fetching**: When a user selects a date, we fetch its entry metadata. If it exists, we run a query to fetch `content` from `diary_entries` and all records in `entry_attachments` where `entry_id = ?`.
- **Month Transition**: When navigating to a new month in the grid, we trigger a query to fetch that month's entries.

### 4. Client-side Image Compression
- Attached images are processed using HTML5 Canvas:
  1. Load file into an `Image` object.
  2. If `width > 1200px`, scale down to `1200px` width maintaining aspect ratio.
  3. Draw onto an off-screen `<canvas>`.
  4. Call `canvas.toDataURL('image/webp', 0.8)` or fallback to `image/jpeg` to obtain a compressed base64 payload.

### 5. Custom WYSIWYG Editor
- A beautifully styled `contenteditable` container with a floating/sticky rich-text toolbar (Bold, Italic, Headings, Lists, Insert Image).
- Drag-and-drop triggers compression, generates a local object URL (for responsive previewing) and inserts an `<img>` tag with `data-attachment-id`.
- The in-memory state tracks a map of `{ attachmentId: compressedBase64 }`. When saving, only attachments whose `data-attachment-id` are present in the editor's HTML are persisted.

## Risks / Trade-offs

- **[Risk] Network Latency on Date Selection** → *Mitigation*: Display a beautiful skeleton state loader in the main content pane while fetching the entry content and attachments from Turso.
- **[Risk] Credentials Exposure** → *Mitigation*: The connection parameters are stored in client-side code as requested. Since it is a client-side only app, we note this risk and accept it per current architecture instructions.
- **[Risk] Unsaved Data Loss** → *Mitigation*: Prompt the user with a confirmation modal if they attempt to switch dates, toggle modes, or close the window while the editor state is dirty.
