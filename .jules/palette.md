## 2024-11-12 - Explicit .accessibilityLabel() alongside custom .hoverTooltip() for Icon-only Buttons
**Learning:** In this SwiftUI codebase, the custom `.hoverTooltip(_)` modifier on icon-only buttons does not automatically provide an accessibility label. Icon-only buttons with just `.hoverTooltip()` are missing context for VoiceOver and screen readers.
**Action:** Explicitly include `.accessibilityLabel(_)` alongside `.hoverTooltip()` on icon-only buttons to ensure full screen reader accessibility.

## 2024-03-24 - Accessibility labels for custom hoverTooltip
**Learning:** The codebase has a custom modifier `.hoverTooltip` used on buttons. However, it does not automatically add an accessibility label, requiring explicit `.accessibilityLabel` along with it on icon-only buttons for screen readers to announce them correctly. This is documented in memory as well.
**Action:** When adding or modifying icon-only buttons with `.hoverTooltip`, ensure they also have an `.accessibilityLabel`.
