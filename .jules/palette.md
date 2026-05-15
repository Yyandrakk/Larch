## 2024-05-15 - Add Missing Layout Accessibility Attributes

**Learning:** When navigating between screens, screen readers depend on `aria-current="page"` to know which navigation item corresponds to the currently active view. Icon-only buttons or trigger components without explicit `aria-label`s fail to communicate their purpose. Dropdown menus need `aria-haspopup="menu"` and `aria-expanded` to signal their interactive state to assistive tech.

**Action:** Whenever building or modifying layout navigation, always ensure active states utilize `aria-current="page"`, and that interactive icon triggers are either wrapped in tooltips providing the `aria-label` or explicitly contain accessible names.
