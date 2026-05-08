## 2024-05-08 - Conditional ARIA attributes in Svelte

**Learning:** In Svelte, setting an HTML attribute to `undefined` (e.g., `aria-current={condition ? 'page' : undefined}`) completely removes the attribute from the rendered DOM. This correctly conforms to accessibility specifications where certain states rely on the absence of the attribute rather than a false/empty value.
**Action:** When conditionally applying ARIA attributes where the 'false' state requires the attribute to not exist, use `undefined` rather than `null` or `false` in Svelte templates.
