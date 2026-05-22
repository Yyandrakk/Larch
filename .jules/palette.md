
## $(date +%Y-%m-%d) - Instance Type Toggle Group Accessibility
**Learning:** Svelte's compiler correctly flags unassociated `<label>` elements when building custom radio groups. Using a `<label>` as a visual group title above custom radio inputs (where each input has its own label) creates an a11y warning `a11y_label_has_associated_control`.
**Action:** When creating custom radio groups, use a `<div>` with an `id` for the group title, and wrap the entire group in a container with `role="radiogroup"` and `aria-labelledby="[id]"`. This satisfies both the Svelte compiler and provides the correct semantic structure for screen readers.
