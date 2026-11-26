# Selectors

Every component defines a CSS Selector that determines how the component is used. Angular supports a subset of basic CSS selector types in component selectors:

- **Type Selector**: Matches elements based on their _HTML tag name_, or node name (e.g., `profile-photo`).
- **Attribute Selector**: Matches elements based on the presence of an _HTML attribute_, and optionally an exact value (e.g. `[dropzone]`, `[type="reset"]`).
- **Class Selector**: Matches element based on the presence of a _CSS class_.

## When to use an attribute selector
