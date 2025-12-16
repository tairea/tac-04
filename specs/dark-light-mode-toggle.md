# Feature: Dark/Light Mode Toggle

## Feature Description
A theme toggle button positioned in the top right corner of the application that allows users to switch between dark mode and light mode. The toggle will persist the user's theme preference in localStorage and automatically apply it on page load. The implementation will update CSS custom properties (CSS variables) to seamlessly transition between color schemes throughout the entire application.

## User Story
As a user
I want to toggle between dark and light mode
So that I can customize the interface to match my preference and reduce eye strain in different lighting conditions

## Problem Statement
The current application only supports a light theme with a fixed color palette. Users working in low-light environments may experience eye strain from the bright interface. Similarly, some users simply prefer dark interfaces for aesthetic or accessibility reasons. Without a theme toggle, users cannot customize the visual experience to their preferences or environmental conditions.

## Solution Statement
Implement a theme toggle button in the top right corner of the header that switches between dark and light modes. The solution will use CSS custom properties defined in `:root` and `[data-theme="dark"]` selectors, allowing for clean, maintainable theme switching. User preference will be stored in localStorage and automatically applied on page load. The toggle will feature a smooth transition effect and use appropriate icons (sun/moon) to clearly indicate the current theme state.

## Relevant Files
Use these files to implement the feature:

**Client-side files:**
- `app/client/index.html` - Add header with theme toggle button in top right corner
- `app/client/src/main.ts` - Add theme initialization and toggle logic
- `app/client/src/style.css` - Add dark mode CSS variables and theme-specific styles
- `app/client/src/types.d.ts` - Add TypeScript types for theme state

**Reasoning:**
- `index.html` is where the UI structure needs to be modified to include a header section with the toggle button positioned in the top right
- `main.ts` contains the application initialization logic and is the appropriate place to initialize theme state, load preferences from localStorage, and handle toggle interactions
- `style.css` already defines CSS custom properties in `:root` which makes it ideal for extending with dark mode variables
- `types.d.ts` ensures type safety for theme-related state management

### New Files
No new files are required. This feature will be implemented by extending existing files only.

## Implementation Plan
### Phase 1: Foundation
Set up the dark mode color palette by defining CSS custom properties for dark theme. Add a `[data-theme="dark"]` selector to `style.css` with appropriate color values that maintain good contrast and readability while being easy on the eyes in low-light conditions.

### Phase 2: Core Implementation
Create the toggle button UI in the HTML with appropriate styling. Implement the theme toggle logic in TypeScript that switches the `data-theme` attribute on the document root element. Add localStorage persistence to remember user preferences across sessions.

### Phase 3: Integration
Connect the toggle button to the theme switching logic with event listeners. Add smooth CSS transitions for theme changes. Implement theme initialization on page load to respect saved preferences. Test all UI components (buttons, tables, modals, forms) in both light and dark modes to ensure proper contrast and readability.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Define Dark Mode Color Palette
- Open `app/client/src/style.css`
- Add a `[data-theme="dark"]` selector after the existing `:root` selector
- Define dark mode color variables with appropriate values:
  - `--primary-color`: Lighter purple for better visibility on dark backgrounds
  - `--secondary-color`: Adjusted gradient color for dark mode
  - `--background`: Dark background color (e.g., `#1a1a1a` or `#0d1117`)
  - `--surface`: Slightly lighter dark color for cards/panels (e.g., `#242424` or `#161b22`)
  - `--text-primary`: Light text color for readability (e.g., `#e6e6e6` or `#c9d1d9`)
  - `--text-secondary`: Muted light color for secondary text (e.g., `#a8a8a8` or `#8b949e`)
  - `--border-color`: Subtle border color for dark mode (e.g., `#404040` or `#30363d`)
  - `--error-color`: Red that works on dark backgrounds (e.g., `#f85149`)
  - `--success-color`: Green that works on dark backgrounds (e.g., `#3fb950`)
- Add smooth transition for theme changes: `transition: background-color 0.3s ease, color 0.3s ease;` to body and major elements

### Create Header Structure with Toggle Button
- Open `app/client/index.html`
- Add a header section at the very top of the `.container` div (before the `<h1>`)
- Create the header with flex layout to position content at opposite ends
- Add a logo/title section on the left (can be the existing h1 moved here)
- Add a theme toggle button on the right with:
  - Class name: `theme-toggle-button`
  - ID: `theme-toggle`
  - Initial content: Sun icon (☀️) for light mode
  - Title attribute: "Toggle dark mode"
  - ARIA label for accessibility: `aria-label="Toggle dark mode"`
- Update the main h1 to be part of the header or adjust styling accordingly

### Style the Header and Toggle Button
- Open `app/client/src/style.css`
- Add styles for the new header:
  - `.app-header`: flex container with space-between alignment, padding, margin-bottom
  - Position elements appropriately with left title and right button
- Style `.theme-toggle-button`:
  - Background: transparent or subtle background
  - Border: 2px solid with theme-aware color
  - Border-radius: 8px for consistency with existing buttons
  - Padding: 0.75rem
  - Cursor: pointer
  - Font-size: 1.5rem for icon visibility
  - Transition: all 0.3s for smooth hover effects
  - Hover state: subtle background color and transform
- Ensure the toggle button is clearly visible in both light and dark modes
- Add responsive considerations if needed (though desktop is primary focus)

### Implement Theme Toggle Logic
- Open `app/client/src/main.ts`
- Add theme-related constants at the top:
  - `THEME_STORAGE_KEY = 'theme-preference'`
  - `DARK_THEME = 'dark'`
  - `LIGHT_THEME = 'light'`
- Create `initializeTheme()` function that:
  - Reads theme preference from localStorage
  - Applies the saved theme or defaults to light mode
  - Sets the `data-theme` attribute on `document.documentElement`
  - Updates the toggle button icon and aria-label based on current theme
- Create `toggleTheme()` function that:
  - Gets current theme from `document.documentElement.getAttribute('data-theme')`
  - Switches to the opposite theme
  - Updates `data-theme` attribute on document root
  - Saves new preference to localStorage
  - Updates toggle button icon (☀️ for light, 🌙 for dark)
  - Updates aria-label for accessibility
- Create `updateThemeToggleButton(theme: string)` helper function to centralize button icon updates

### Wire Up Theme Toggle Events
- In the existing `initializeTheme()` or create new initialization function
- Call `initializeTheme()` at the very start of the DOMContentLoaded event (before other initializations)
- Add click event listener to the theme toggle button that calls `toggleTheme()`
- Ensure the theme is applied before the page renders to prevent flash of wrong theme

### Test All UI Components in Both Themes
- Start the application with `./scripts/start.sh`
- Test light mode (default):
  - Query input section: check text contrast, border visibility, focus states
  - Buttons: verify gradient looks good, hover effects work
  - Results section: check table readability, border visibility
  - Modal: verify backdrop, content background, close button contrast
  - Upload section: check drop zone appearance, sample data buttons
  - Tables list: verify table items, column tags, remove buttons
- Toggle to dark mode by clicking the theme toggle button
- Test all the same components in dark mode:
  - Verify text is readable with good contrast
  - Check that borders are visible but not too harsh
  - Ensure buttons have good contrast and hover states work
  - Verify modals have appropriate backdrop and content contrast
  - Check that success/error messages are readable
- Toggle back to light mode and verify the change is smooth
- Refresh the page and verify the theme preference is remembered
- Open browser DevTools and clear localStorage, refresh to verify default is light mode

### Write Unit Tests for Theme Logic
- Open `app/server/tests/` directory (note: client tests would normally go in client directory if Jest/Vitest were set up)
- Since the project uses Python tests and doesn't have a frontend test framework configured, document the test scenarios instead:
  - Test scenario 1: Default theme is light when no preference is saved
  - Test scenario 2: Saved theme preference is loaded on initialization
  - Test scenario 3: Toggle switches from light to dark
  - Test scenario 4: Toggle switches from dark to light
  - Test scenario 5: Theme preference is saved to localStorage after toggle
  - Test scenario 6: Button icon updates correctly based on theme
  - Test scenario 7: ARIA labels update for accessibility
- Create a manual testing checklist in the spec file notes section

### Add TypeScript Type Definitions
- Open `app/client/src/types.d.ts`
- Add theme-related types at the end of the file:
  ```typescript
  // Theme Types
  type Theme = 'light' | 'dark';

  interface ThemePreference {
    theme: Theme;
    lastUpdated: string;
  }
  ```
- These types can be used for future enhancements like theme preference API sync

### Polish and Refinement
- Review all color transitions for smoothness
- Ensure the toggle button has appropriate focus states for keyboard navigation
- Add keyboard shortcut support (optional enhancement): Ctrl+Shift+T to toggle theme
- Verify WCAG contrast ratios meet accessibility standards for both themes
- Test with browser zoom at 150% and 200% to ensure layout remains intact
- Check that any inline styles or dynamically generated styles respect the theme

### Run Validation Commands
- Execute all validation commands to ensure zero regressions
- Test server functionality remains unaffected (theme is client-only)
- Verify the application builds successfully with TypeScript compilation
- Manually test all user flows in both themes to ensure complete coverage

## Testing Strategy
### Unit Tests
Since the project doesn't have a frontend testing framework (Jest/Vitest) configured, testing will be primarily manual with documented test scenarios:

**Theme Initialization Tests:**
- Verify default theme is light when localStorage is empty
- Verify saved theme preference loads correctly from localStorage
- Verify data-theme attribute is set correctly on document root

**Theme Toggle Tests:**
- Verify clicking toggle button switches theme from light to dark
- Verify clicking toggle button switches theme from dark to light
- Verify theme preference is saved to localStorage after each toggle
- Verify toggle button icon changes appropriately (☀️ ↔ 🌙)

**Persistence Tests:**
- Verify theme persists across page refreshes
- Verify theme persists across browser sessions
- Verify clearing localStorage resets to default light theme

### Integration Tests
**Visual Integration Tests:**
- All existing UI components render correctly in light mode
- All existing UI components render correctly in dark mode
- Color transitions are smooth and complete (no flickering or partial updates)
- No flash of unstyled content (FOUC) or wrong theme on initial load

**Cross-browser Tests:**
- Chrome/Edge: localStorage persistence, CSS variables, transitions
- Firefox: localStorage persistence, CSS variables, transitions
- Safari: localStorage persistence, CSS variables, transitions

**Accessibility Tests:**
- Toggle button is keyboard accessible (Tab navigation, Enter/Space to activate)
- ARIA labels are present and update correctly
- Color contrast meets WCAG AA standards in both themes
- Focus indicators are visible in both themes

### Edge Cases
- **User with prefers-color-scheme media query**: Initially respect system preference, but honor explicit toggle choice (future enhancement potential)
- **LocalStorage disabled/unavailable**: Theme defaults to light, toggle still works within session
- **Rapid theme toggling**: Ensure transitions complete properly without visual glitches
- **Page loaded in background tab**: Theme applies correctly when tab becomes active
- **Multiple tabs open**: Each tab maintains its own theme state (note: cross-tab sync is out of scope)
- **Very long page scrolling**: Ensure theme applies to all elements even if not initially visible
- **Modal open during theme toggle**: Modal and backdrop transition smoothly with rest of page
- **Dynamically created elements**: Success/error messages created after theme toggle respect current theme

## Acceptance Criteria
- [ ] Theme toggle button is visible and positioned in the top right corner of the application
- [ ] Button displays appropriate icon: ☀️ (sun) in light mode, 🌙 (moon) in dark mode
- [ ] Clicking the toggle button switches between light and dark themes
- [ ] Theme transitions smoothly with CSS transitions (no jarring color changes)
- [ ] User's theme preference is saved to localStorage
- [ ] Theme preference persists across page refreshes and browser sessions
- [ ] Default theme is light mode when no preference is saved
- [ ] All text remains readable in both themes (good contrast ratios)
- [ ] All UI components (buttons, tables, modals, forms, inputs) work correctly in both themes
- [ ] Borders and dividers are visible but not harsh in both themes
- [ ] Error messages and success messages have appropriate contrast in both themes
- [ ] Toggle button has accessible ARIA labels
- [ ] Toggle button is keyboard accessible and has visible focus state
- [ ] No console errors related to theme functionality
- [ ] TypeScript compiles without errors
- [ ] Server tests continue to pass (no regression)
- [ ] No flash of wrong theme on page load

## Validation Commands
Execute every command to validate the feature works correctly with zero regressions.

- `cd app/server && uv run pytest` - Run server tests to validate no regressions
- `cd app/client && npm run build` - Build client to validate TypeScript compilation succeeds
- `./scripts/start.sh` - Start the application to manually test the theme toggle functionality
- Manual validation checklist:
  1. Open application in browser at http://localhost:5173
  2. Verify default theme is light mode
  3. Click theme toggle button in top right corner
  4. Verify theme switches to dark mode
  5. Verify button icon changes from ☀️ to 🌙
  6. Verify all page elements transition smoothly
  7. Check all sections: query input, results table, tables list, modal
  8. Refresh the page with Ctrl+R or Cmd+R
  9. Verify dark mode persists after refresh
  10. Toggle back to light mode
  11. Verify button icon changes from 🌙 to ☀️
  12. Verify all page elements look correct in light mode
  13. Open browser DevTools → Application → Local Storage
  14. Verify `theme-preference` key exists with correct value
  15. Delete the `theme-preference` key
  16. Refresh the page
  17. Verify application defaults to light mode
  18. Test keyboard navigation: Tab to toggle button, press Enter
  19. Verify theme toggles with keyboard interaction
  20. Test all interactive elements (upload, query, remove table) in both themes
  21. Test uploading sample data and querying in both themes
  22. Open modal in light mode, toggle to dark mode with modal open
  23. Verify modal transitions correctly
  24. Press Ctrl+C in terminal to stop the application

## Notes

### Color Palette Recommendations
For the dark mode palette, consider these industry-standard dark theme colors:

**GitHub Dark Theme inspired:**
- Background: `#0d1117`
- Surface: `#161b22`
- Text Primary: `#c9d1d9`
- Text Secondary: `#8b949e`
- Border: `#30363d`

**Generic Dark Theme:**
- Background: `#1a1a1a`
- Surface: `#242424`
- Text Primary: `#e6e6e6`
- Text Secondary: `#a8a8a8`
- Border: `#404040`

Both options provide good contrast ratios and reduced eye strain.

### Future Enhancements
- **System preference detection**: Use `prefers-color-scheme` media query to default to system theme
- **Smooth transition on first load**: Prevent any flash of wrong theme with inline script
- **Theme API**: Store theme preference on server for sync across devices (requires authentication)
- **Additional themes**: Support for high contrast mode or custom color schemes
- **Keyboard shortcut**: Add Ctrl+Shift+T (or Cmd+Shift+T on Mac) to toggle theme
- **Animated toggle**: Use a more sophisticated toggle component with smooth icon transitions

### Accessibility Considerations
- Ensure minimum contrast ratio of 4.5:1 for normal text (WCAG AA standard)
- Ensure minimum contrast ratio of 3:1 for large text (18pt+) and UI components
- Test with screen readers to ensure toggle button announces current state
- Verify focus indicators are visible in both themes
- Consider users with photosensitivity: transition times should be brief (0.3s is good)

### Development Notes
- No backend changes required; this is purely a client-side feature
- No new dependencies needed; uses vanilla CSS and TypeScript
- localStorage is used instead of cookies to avoid unnecessary server overhead
- CSS custom properties provide excellent browser support (all modern browsers)
- The toggle button uses emoji icons for simplicity; SVG icons could be used for more polished UI
- The feature is designed to be non-intrusive and doesn't affect any existing functionality
