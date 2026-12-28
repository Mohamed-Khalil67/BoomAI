<!-- ai-skills: managed file. Re-running the installer updates it; put project-specific rules in your own docs. -->
# Accessibility conventions

Accessibility is part of done.
- Must pass all AXE checks and meet WCAG AA.
- Focus management: visible focus, logical order, focus moved and restored for dialogs and route changes.
- Colour contrast meets AA for text and UI controls.
- Correct ARIA; prefer native elements over ARIA roles.
- Everything works with the keyboard alone.
- One `h1`, logical heading order, landmarks. Every control has an accessible name; images have meaningful `alt` (empty when decorative).
- Form errors are linked with `aria-describedby` and `aria-invalid`, never colour alone.
- Announce dynamic updates with `aria-live` regions, sparingly. Targets are at least 24x24 CSS px.
- Content reflows at 320px width and survives 200% zoom.
