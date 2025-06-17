### Accessibility

react-d-calendar is designed with accessibility in mind:
* **ARIA Labels**: All interactive elements have appropriate ARIA labels.
* **Keyboard Navigation**: Use arrow keys to navigate days, Enter/Space to select, and Backspace to drill up.
* **Screen Reader Support:** Compatible with screen readers via ARIA live regions and descriptive labels.
* **Focus Management:** Ensures focus is maintained during navigation and view changes.

Best Practices
* Provide meaningful navigationAriaLabel and navigationAriaLive props.
* Test with screen readers like NVDA or VoiceOver.
* Ensure sufficient color contrast for all themes.