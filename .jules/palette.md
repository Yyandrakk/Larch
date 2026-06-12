## 2024-05-14 - Active State Navigation Accessibility
**Learning:** In Svelte, setting an HTML attribute to `undefined` (e.g., `aria-current={condition ? 'page' : undefined}`) completely removes the attribute from the rendered DOM, which correctly conforms to accessibility specifications for absent states, making it a robust pattern for indicating active states in navigation links.
**Action:** Always use conditional undefined for boolean/stateful ARIA attributes in Svelte components to avoid rendering `aria-current="false"` or empty attributes, which can confuse screen readers.
