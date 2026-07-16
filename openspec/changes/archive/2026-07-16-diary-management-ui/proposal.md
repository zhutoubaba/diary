## Why

The purpose of this change is to build a high-performance, single-file prototype of a Diary Management UI. It demonstrates a dynamic sidebar calendar with two synchronized viewing modes (Expanded monthly grid and Collapsed infinite vertical day rail) and an editorial-style main content pane. This serves as a production-ready, interactive frontend prototype for users to manage diary entries with instant synchronization, micro-animations, and dynamic rendering.

## What Changes

- Create a single-file application `index.html` that contains all the structure, styles, and logic for the Diary Management UI.
- Implement global state management using Vanilla JS to handle active date, sidebar modes, and diary entries.
- Add responsive layouts supporting desktop and mobile screens, using Tailwind CSS and CSS transitions for resizing and collapsing sidebar.
- Implement Mode A: Expanded Calendar displaying a 6-row monthly grid with indicators for days containing diary entries.
- Implement Mode B: Collapsed Calendar displaying an infinite vertical day rail with virtual scrolling/windowing behavior and dynamic month banner injection.
- Create a Right-Side Main Content Panel displaying the selected diary entry or an empty state allowing creation of new entries, syncing changes back to the calendar indicator in real-time.

## Capabilities

### New Capabilities
- `diary-management-ui`: Dynamic double-mode calendar sidebar and editorial diary editor with real-time state sync and infinite scrolling.

### Modified Capabilities
<!-- None -->

## Impact

- Creates `index.html` in the workspace root.
- Runs entirely in the browser with Tailwind CSS and Lucide Icons loaded via CDN.
