# TodoMVC (React) — Comprehensive Test Plan

URL under test: https://todomvc.com/examples/react/dist/

Generated: 2025-11-14

## Executive summary

This test plan covers functional, edge-case, and accessibility testing for the TodoMVC React example application (a single-page todo list manager). The goal is to provide clear, executable scenarios for QA and developers to validate correctness, robustness, and basic performance/usability.

Assumption: tests start from a blank/fresh state (localStorage cleared). Testers should run in a modern browser (Chrome, Firefox, Safari) and note browser/version when reporting issues.

## Application overview

Core features to test:
- Add new todos
- Edit existing todos
- Mark todos complete / active
- Delete individual todos
- Mark all as complete / active (bulk toggle)
- Clear completed todos
- Filter view: All / Active / Completed (and URL routing)
- Active items counter
- Persistence in browser storage (localStorage)
- Keyboard accessibility and basic screen-reader friendliness

## Testing scope
Included:
- Functional behavior across flows and controls
- Edge cases: empty input, long text, special characters, duplicates
- Persistence and routing
- Accessibility keyboard flows
- Basic performance (rapid add/delete)

Excluded:
- Cross-origin integrations (none)
- Browser crash / extreme stress testing beyond rapid operations

## Test setup / environment
- Start with a cleared localStorage for the site (or use an incognito window)
- Use modern browsers: Chrome (latest), Firefox (latest), Safari (macOS latest)
- Screen sizes: desktop (≥1280x800) and mobile narrow width (≤375px)
- Network: normal connectivity (offline tests listed separately)

Assumptions about initial state:
- Application loads with zero todos
- Input placeholder reads "What needs to be done?" (app UI present)

Success criteria (global):
- All scenarios pass reproducibly: UI behaves as described in expected results
- No uncaught exceptions appear in the console for tested flows
- LocalStorage values reflect expected list state after operations

Failure conditions (global):
- UI doesn't reflect state changes (e.g., todo not visible after adding)
- Filtering doesn't match displayed list
- Active counter inconsistent with visible todos
- Broken routing (filter URL doesn't show correct filter)

## Personas / user types
- Casual user: adds, completes, deletes items
- Power user: edits, uses keyboard shortcuts, bulk operations
- Screen reader user: relies on labels, keyboard navigation

---

## Test scenarios
Each scenario assumes a fresh browser context unless noted.

### 1. Adding new todos — Happy path
Steps:
1. Focus the new-todo input (placeholder: "What needs to be done?")
2. Type "Buy groceries"
3. Press Enter

Expected results:
- New todo appears at the bottom/top of the list (consistent with app)
- Checkbox for the todo is unchecked
- The input is cleared after pressing Enter
- The items counter shows "1 item left"
- LocalStorage contains the new todo entry

Success: UI shows the item and counter updates. Failure: item not visible or counter wrong.

### 2. Add multiple todos rapidly
Steps:
1. Add 20 todos in quick succession using keyboard (type + Enter)

Expected:
- All 20 todos are added without UI freezes
- Counter shows "20 items left"
- No uncaught errors in console

Edge: If UI becomes unresponsive, note performance degradation and exact steps.

### 3. Reject empty submissions
Steps:
1. Focus input and press Enter while empty
2. Type spaces only and press Enter

Expected:
- No new todo is created
- Input remains empty/trimmed
- Counter stays at 0

### 4. Add todo with leading/trailing spaces and trimming
Steps:
1. Type "   Walk dog   " and press Enter

Expected:
- App trims input and saves "Walk dog" (no surrounding spaces), or if app keeps spaces, document it as expected behavior
- Counter increments

Notes: If app behavior is ambiguous, capture actual behavior and discuss with product.

### 5. Add very long todo text
Steps:
1. Paste a 5000-character string into the input and press Enter

Expected:
- Todo is created (visual may wrap/truncate as per UI)
- No crash
- LocalStorage stores the text (or truncates with documented limit)

Failure: data loss or app crash.

### 6. Add todo with special characters / emoji / non-Latin chars
Steps:
1. Type "買牛奶 🛒 — mañana" and press Enter

Expected:
- Text displays correctly
- LocalStorage preserves Unicode characters

### 7. Edit a todo — Happy path
Pre-seed: create a todo "Read book"

Steps:
1. Double-click the todo label (or click edit affordance)
2. Change text to "Read two books" and press Enter

Expected:
- Label updates to new text
- LocalStorage reflects change

### 8. Edit to empty — expected deletion behavior
Pre-seed: create a todo "Short"

Steps:
1. Edit the todo and remove all characters, press Enter

Expected:
- Per canonical TodoMVC, editing to an empty string deletes the todo. Confirm and document behavior. Either deletion or keeping empty string must be consistent.

Success: Behavior matches the documented expectation; otherwise log as defect.

### 9. Cancel edit with Escape key
Pre-seed: create "Plan trip"

Steps:
1. Enter edit mode
2. Change text to "Plan big trip"
3. Press Escape

Expected:
- Original text remains ("Plan trip")
- No change persisted in LocalStorage

### 10. Toggle single todo complete/uncomplete
Pre-seed: create "Pay bills"

Steps:
1. Click the checkbox for the todo

Expected:
- Item gets completed styling (strikethrough/opacity)
- Counter decrements
- LocalStorage marks the todo as completed
2. Click checkbox again

Expected:
- Item reverts to active styling
- Counter increments

### 11. Delete a todo
Pre-seed: add "Old item"

Steps:
1. Hover the todo and click the delete button (or reveal and click)

Expected:
- Todo is removed from the list
- Counter adjusts
- LocalStorage no longer contains the item

### 12. Mark all as complete / toggle all
Pre-seed: add 3 todos

Steps:
1. Click the "toggle all" checkbox at the top

Expected:
- All todos become completed
- Counter shows "0 items left"
- Clicking toggle again marks all active

### 13. Clear completed
Pre-seed: add and complete 2 of 3 todos

Steps:
1. Click "Clear completed"

Expected:
- Completed todos are removed
- Remaining active todos persist
- Button disappears if no completed items exist

### 14. Filtering: All / Active / Completed
Pre-seed: add 3 todos, complete 1

Steps:
1. Click "Active"

Expected:
- Only active todos visible
2. Click "Completed"

Expected:
- Only completed todos visible
3. Click "All"

Expected:
- All todos visible

### 15. URL routing for filters
Pre-seed: add 2 todos, complete 1

Steps:
1. Navigate to URL with #/active

Expected:
- App loads showing only active todos
2. Navigate to #/completed and #/all

Expected:
- Corresponding filters apply on load

### 16. Persistence across reload
Pre-seed: add several todos and mark some complete

Steps:
1. Reload the page

Expected:
- Todos and statuses persist
- Correct filter applies if URL contains filter

### 17. Duplicate titles
Steps:
1. Add "Todo" twice

Expected:
- Both items are created and independently manageable

### 18. Keyboard accessibility
Steps:
1. Tab to input, type and press Enter
2. Use Tab to reach list items and checkboxes
3. Use keyboard to invoke edit (e.g., Enter or double Enter pattern depending on app)

Expected:
- All primary actions are reachable by keyboard
- Focus order is logical

### 19. Screen reader / semantic markup checks
Checks (manual or automated):
- Verify inputs and buttons have accessible names/labels
- List items use semantic markup (e.g., <ul>/<li>)
- Completed state is exposed (aria-checked, etc.)

Expected:
- App meets basic A11y checks (no missing labels for primary controls)

### 20. Offline behavior (basic)
Steps:
1. With a seeded list, put the browser in offline mode
2. Add a todo (observe behavior)

Expected:
- Depending on app design: either warn that persistence may fail, or add locally and persist when back online. Document actual behavior.

### 21. LocalStorage capacity / corruption (edge)
Steps:
1. Simulate localStorage full or corrupt value for the app key

Expected:
- App fails gracefully (error handled, UI message or console error) and does not crash the page

### 22. Responsive layout checks
Steps:
1. Resize to mobile width
2. Verify input, list, counters and controls remain usable

Expected:
- Controls are reachable and readable at narrow widths

### 23. Concurrency / race conditions (optional)
Steps:
1. Rapidly toggle complete/uncomplete, edit and delete in quick sequences

Expected:
- App maintains consistent state; no duplicate entries or phantom items

---

## Test data examples
- Short text: "Buy milk"
- Long text: 5,000 'a' characters
- Unicode: "買牛奶 🛒 — mañana"
- Leading spaces: "  Trim me"

## Pass/fail criteria per scenario
Each scenario is a pass if all Expected Results are met. If one or more expected results fail, mark scenario as fail and attach reproduction steps, browser, OS, and console errors.

## Notes for automation
- Each scenario is suitable for automation with Playwright or Cypress. Use seeded test isolation: clear localStorage before each test.
- Use selectors that are stable (data-testid or role and text). If app lacks stable selectors, use label text combined with role queries.

## Traceability matrix (high level)
- Add todos -> scenarios 1,2,3,4,5
- Edit -> 7,8,9
- Toggle -> 10,12
- Delete -> 11,13
- Filter & routing -> 14,15
- Persistence -> 16
- Accessibility -> 18,19

---

## How to run these tests manually (suggested checklist)
1. Open a fresh browser/incognito
2. Navigate to https://todomvc.com/examples/react/dist/
3. Follow each scenario's numbered steps and record results
4. Note browser console errors and localStorage contents when failures occur

## Appendix: quick automation hints (Playwright)
- Clear storage before tests: await context.clearCookies(); await context.clearPermissions(); and use page.evaluate(() => localStorage.clear());
- Use role and placeholder selectors: page.getByPlaceholder('What needs to be done?')

---

End of test plan.
