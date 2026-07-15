## ADDED Requirements

### Requirement: Global State Synchronization
The system SHALL maintain a single, synchronized global state object tracking the selected date, sidebar layout mode, and diary entries.

#### Scenario: Verify initial state load
- **WHEN** the application loads
- **THEN** the global state SHALL initialize with selectedDate set to '2026-07-15', sidebarMode set to 'expanded', and mock entries loaded for '2026-07-14', '2026-07-15', and '2026-07-18'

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
The system SHALL display an editorial-style editor for the selected date, supporting real-time auto-saving and calendar indicator updating.

#### Scenario: Edit diary entry
- **WHEN** the user edits the title or content of the diary entry in the main text area
- **THEN** the system SHALL save changes back to state.entries in real-time, and update the entry indicator dot on the calendar day cards instantly
