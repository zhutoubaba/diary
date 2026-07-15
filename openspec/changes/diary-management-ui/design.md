## Context

The request is to construct a high-performance, single-file Diary Management UI. It must contain all styling (using Tailwind CSS via CDN) and logic in a single production-ready `index.html` file. The primary challenge is creating a highly performant, custom-made infinite scrolling vertical rail for calendar days in collapsed mode without heavy frameworks, and keeping it synchronized with the monthly calendar grid and editor panel.

## Goals / Non-Goals

**Goals:**
- Implement state synchronization using a unified state object.
- Provide a smooth monthly grid calendar.
- Create an infinite scroll vertical day rail with Month Banner dividers and zero scroll jump on prepend.
- Support real-time entry editing, showing visual indicators on the calendar instantly.
- Create a premium, editorial minimalist visual design with soft color palettes and micro-animations.

**Non-Goals:**
- Using third-party calendar libraries (e.g., FullCalendar).
- Implementing a backend database (everything will run in memory with initial mock data).
- Multi-user authentication.

## Decisions

### 1. State Management & Render Pipeline
- **Decision**: Single global state object with localized selective re-renders.
- **Rationale**: Since it's a single-file Vanilla JS application, full page re-renders on every keystroke in the editor would be expensive and reset cursor position. We will use a reactive approach:
  - Date changes trigger full grid/rail updates or scrolls.
  - Text input in the editor updates state and performs localized DOM updates on the respective calendar element's indicator dot directly.

### 2. Infinite Scroll & Jump-free Prepending
- **Decision**: Scroll-event-based dynamic loading with scroll-height offsets.
- **Rationale**: 
  - To implement the infinite vertical rail, we render days in a container with `overflow-y: scroll` and `scrollbar-width: none`.
  - When scrolling close to the top (`scrollTop < 100px`), we generate and prepend 15 days before the oldest date.
  - To prevent scroll jumping when new elements are added to the top:
    1. Capture `scrollHeight` prior to adding elements.
    2. Insert new elements at the top of the container.
    3. Calculate the difference in `scrollHeight`.
    4. Add the difference directly to `scrollTop` (e.g., `container.scrollTop += (newHeight - oldHeight)`).
  - Pruning: To keep the DOM light, we keep a window of days (e.g., 90 days total: 45 before and 45 after the selected date). When scrolling far from the center, we rebuild the list centered around the current focus date.

### 3. Date Utilities & Calendar Grid Math
- **Decision**: Native JS `Date` logic with manual grid calculation.
- **Rationale**: 
  - Expanded monthly view needs a 6-row, 7-column grid (42 days total).
  - Calculate the first day of the month using `new Date(year, month, 1).getDay()`.
  - Fill preceding month days and succeeding month days using standard offset arithmetic, styling them with `opacity-40` or similar visual markers.

### 4. Visual Styling & Themes
- **Decision**: Editorial minimalist design using zinc/slate grays, Outfit/Inter typography, and a calm Accent color (e.g., deep Indigo).
- **Rationale**: Creates a premium, distraction-free writing environment. Uses elegant borders, smooth transitions on hover/active states, and glassmorphic card styles.

## Risks / Trade-offs

- **[Risk] DOM Bloat in Collapsed Rail** → *Mitigation*: Limit the vertical timeline list to a sliding window of 90 days around the active date. When the user scrolls past these boundaries, rebuild the list centered on the new scroll edge.
- **[Risk] Cursor Jump in Text Editor** → *Mitigation*: We will perform one-way updates: typing in the editor writes to the state and queries the active calendar cell DOM to toggle the dot indicator, but does not re-render the editor component itself.
