## 1. Setup and Global State

- [x] 1.1 Create index.html with base structure, modern Google Font, Lucide Icons, and Tailwind CSS CDN
- [x] 1.2 Implement the global state object, initial mock entries, and core update/re-render logic

## 2. Layout & Mode Toggle

- [x] 2.1 Build responsive layout (sidebar + main area) with smooth width transitions and mobile collapsing behavior
- [x] 2.2 Implement sidebar header with toggle button to switch between Expanded and Collapsed modes, with scroll recalculation

## 3. Mode A Monthly Calendar Grid

- [x] 3.1 Write helper functions to compute days in month, starting day offset, and preceding/succeeding month days
- [x] 3.2 Implement Month Grid renderer with header navigation, muted outer days, active selection styling, and entry indicator dashes
- [x] 3.3 Bind click events to calendar cells to update global state and update selection visuals

## 4. Mode B Collapsed Vertical Day Rail

- [x] 4.1 Implement the vertical day rail with hidden scrollbar and continuous timeline styling
- [x] 4.2 Build scroll listener to load days dynamically (prepend/append in blocks of 15 days) and prune distant elements
- [x] 4.3 Add jump-free scrolling offset compensation when prepending elements at the top of the container
- [x] 4.4 Inject Month Banner dividers dynamically between day items when month boundaries are crossed
- [x] 4.5 Implement auto-scroll centering logic to highlight and center the selected date when it changes

## 5. Main Editor Panel & Synchronization

- [x] 5.1 Build the Right-Side editorial panel with formatted date headers, next/prev day buttons, and title/content text editor
- [x] 5.2 Implement the empty state interface with "Write a new entry..." button for dates without entries
- [x] 5.3 Implement live-save event listeners on the inputs to update global state and toggle calendar indicators in real-time

## 6. Verification and Polishing

- [x] 6.1 Verify bi-directional sync (navigation buttons update calendar; calendar clicks update editor)
- [x] 6.2 Test scroll behavior on both desktop and mobile layouts to guarantee zero scroll jumping
- [x] 6.3 Review aesthetics, animations, transitions, and SEO details (titles, headers, semantic elements)

