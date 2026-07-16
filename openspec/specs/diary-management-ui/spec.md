# diary-management-ui

## Purpose
TBD

## Requirements

### Requirement: Global State Synchronization
The system SHALL maintain a single, synchronized global state object tracking the selected date, sidebar layout mode, and diary entries fetched from the Turso database.

#### Scenario: Verify initial state load
- **WHEN** the application loads
- **THEN** the global state SHALL initialize with selectedDate set to the current system date, sidebarMode set to 'expanded', and entry metadata loaded from Turso for only the active month of the current system date

### Requirement: Collapsible Sidebar Layout
The system SHALL display a sidebar layout that transitions smoothly between expanded and collapsed states on desktop, and acts as a collapsible drawer/pane on mobile.

#### Scenario: Toggle sidebar layout on desktop
- **WHEN** the user clicks the sidebar toggle button while in expanded mode
- **THEN** the sidebar width SHALL transition from 320px to 80px and the sidebarMode in state SHALL update to 'collapsed'

### Requirement: Mode A Monthly Calendar Grid
The system SHALL provide an expanded monthly grid showing a standard 6-row calendar layout.

#### Scenario: Click day in monthly grid
- **WHEN** the user clicks an active day in the calendar grid
- **THEN** the system SHALL update state.selectedDate to the clicked date, highlight the selected day, show indicator dots for entries, and render the corresponding entry in the main content pane

#### Scenario: Navigate months in monthly grid
- **WHEN** the user clicks the Next Month or Previous Month navigation buttons
- **THEN** the calendar grid SHALL re-render showing the days of the new target month, keeping the selected date highlighted if it lies within that month

### Requirement: Mode B Collapsed Infinite Vertical Day Rail
The system SHALL provide a collapsed vertical timeline featuring infinite scrolling, dynamic day loading, and month banners.

#### Scenario: Infinite scroll prepends days
- **WHEN** the user scrolls to the top of the vertical rail container
- **THEN** the system SHALL prepend blocks of days and adjust the scroll position to prevent jumping
- **WHEN** scrolling crosses month boundaries, the system SHALL render a sticky or inline month banner separating the days of different months

#### Scenario: Sync scroll position to selected date
- **WHEN** the active date changes or the sidebar mode changes to collapsed
- **THEN** the system SHALL scroll the vertical rail container to ensure the selected date's day card is centered and fully visible

### Requirement: Bi-directional Date Navigation
The main content pane SHALL provide Next and Previous buttons to step through dates sequentially, maintaining full sync with the sidebar.

#### Scenario: Step to next date from main content
- **WHEN** the user clicks the Next Day button in the main panel
- **THEN** the system SHALL update state.selectedDate to the next day, and update the sidebar calendar grid or vertical rail to keep the new active date centered/visible

### Requirement: Editorial Main Content Pane and Live Editing
The system SHALL display an editorial-style editor for the selected date, keeping unsaved changes in local component state and updating the UI indicators upon saving.

#### Scenario: Edit diary entry
- **WHEN** the user edits the title, content, or images of the diary entry in the main editing pane
- **THEN** the changes SHALL be kept strictly in the local unsaved state (making the form dirty and enabling the "Save Changes" button), and upon successfully saving, the entry indicator dot on the calendar day cards SHALL update instantly

### Requirement: Rich Text WYSIWYG Editor
The system SHALL provide a rich text editor interface that allows formatting (such as headers, bold, lists) and supports adding images via file selection or drag-and-drop.

#### Scenario: Insert image to editor
- **WHEN** the user drops an image file onto the editor or selects it via the file input
- **THEN** the editor SHALL show the image embedded in the content flow and update the dirty state of the unsaved entry

### Requirement: Client-Side Image Compression
The system SHALL compress any image attached to the editor on the client side prior to sending it to the Turso database.

#### Scenario: Compress uploaded image
- **WHEN** an image is added by the user
- **THEN** the system SHALL resize the image to a maximum width of 1200px (preserving aspect ratio) and convert it to a compressed WebP or medium-quality JPEG format before compiling the payload

### Requirement: Database Schema and Blob Isolation
The database schema SHALL consist of a `diary_entries` table for metadata (id, date, title, text summary/content, timestamps) and a separate `entry_attachments` table for heavy binary attachments (such as compressed base64 or blob data, with a foreign key back to `diary_entries`).

#### Scenario: Persist entry with attachments
- **WHEN** the user saves a diary entry that contains images
- **THEN** the system SHALL write the entry details to `diary_entries` and the image data to `entry_attachments` linked via the entry's ID using indexes on `created_at DESC` and foreign keys

### Requirement: On-Demand Entry Loading
The system SHALL initialize by loading only minimal metadata (e.g., date, title summary, and indicators) for entries in the same month of the system date. The full body content and attachments of any entry SHALL be loaded only when the user explicitly clicks to view or edit that entry.

#### Scenario: Click entry to view
- **WHEN** the user selects a date from the calendar or vertical rail
- **THEN** the system SHALL send a query to the database to fetch the full entry body and its attachments, then render them in the main panel

### Requirement: Explicit Save Flow
The system SHALL NOT auto-persist edits. It SHALL render a sticky "Save Changes" button that is enabled only when the unsaved changes differ from the database state, and show a loading spinner when a save operation is in progress.

#### Scenario: Perform manual save
- **WHEN** the user edits text or attaches/removes an image and then clicks the "Save Changes" button
- **THEN** the system SHALL trigger a Turso database transaction to persist the changes, show a loading indicator, disable inputs during saving, and update the save state to clean upon completion
