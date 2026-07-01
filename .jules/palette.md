## 2024-05-18 - [Accessibility: Focus Management for Locked Dialogue Options]

**Learning:** Native `disabled` attributes on interactive elements completely remove them from the tab sequence. This means keyboard and screen reader users completely miss the context of _why_ an option might be locked (e.g., missing a required item or skill).
**Action:** Use `aria-disabled="true"` instead of the native `disabled` attribute for interactive elements that users need to know exist, but cannot currently interact with. Always ensure you add a manual check in the click handler (e.g., `if (isDisabled) return;`) to prevent the action from firing. Additionally, ensure the element has a visible focus indicator using `focus-visible` utility classes so keyboard users can tell when the element is focused.

## 2024-05-17 - Keyboard Accessibility Focus States in MainMenu

**Learning:** Found that custom `motion.button` and standard `<button>` elements in `MainMenu.tsx` had custom Tailwind hover/active states but were entirely missing keyboard focus indicators (`focus-visible`). This is a common pattern in highly stylized UIs where default outlines are suppressed (`focus:outline-none`) but not properly replaced with accessible alternatives.
**Action:** When auditing stylized buttons across the app, always verify the presence of `focus-visible` classes (like `focus-visible:ring-2 focus-visible:ring-offset-2`). Use Tailwind's offset rings to ensure the focus state is clearly visible against both dark and light backgrounds.

## 2024-05-18 - [Accessibility: Native Browser Prompts vs Inline Confirmations]

**Learning:** Native browser prompts like `window.confirm()` completely block the UI thread, provide zero visual customization, and are generally jarring for screen reader users as they abruptly trap focus in a system-level dialog without proper context.
**Action:** Replace all `window.confirm()` or `window.alert()` calls with inline UI confirmation dialogs. This ensures focus states can be managed correctly, the styling matches the design system, and screen readers can properly announce the dialog using `role="dialog"` and `aria-modal`.

# 2024-05-24 - Improve Item Merge Discoverability

**Learning:** Hiding core actions until all conditions are met makes them invisible to users. For example, a hidden "Combine Items" button gives no hint that combining items is even a feature.
**Action:** When a core UI action depends on state (like having exactly two items selected), render the button unconditionally but in a disabled state, and use tooltips to explain the requirements.

## 2026-04-11 - [Accessibility: Modal Dialog Attributes]

**Learning:** Components that function as modal dialogs (interrupting the main flow and requiring interaction before returning to the underlying page) should use `role="dialog"` together with `aria-modal="true"` to communicate that the dialog is intended to be modal. However, `aria-modal="true"` does not by itself trap focus or make content outside the dialog inert for assistive technologies.
**Action:** When auditing or creating custom modal dialog components, verify the presence of both `role="dialog"` and `aria-modal="true"`, and also verify the behaviors that make the dialog truly modal: trap focus within the dialog, restore focus when it closes, and make the rest of the UI non-navigable to assistive technologies while the dialog is open (for example with `inert` or `aria-hidden` on background content).

## 2024-04-13 - Linking requirements for disabled list-rendered dialogue options

**Learning:** When using `aria-disabled` on list-rendered list items (e.g. dialogue option buttons in this app) instead of the native `disabled` attribute so the items remain focusable, screen readers won't announce why an action is blocked. Putting requirement or error text as a sibling element inside the same button structure doesn't automatically mean the screen reader will associate that specific contextual text with the button state.

**Action:** Always link contextual requirement or error text specifically to the `aria-disabled` button using a dynamically generated unique `id` on the text container and referencing it via `aria-describedby` on the button itself. This is especially critical for dynamically generated lists of options.

## 2026-04-14 - Focus Ring on Interactive Scroll Containers

**Learning:** Scrollable containers (like `overflow-y-auto`) that have a `tabIndex={0}` to make them keyboard accessible (so users can scroll using keyboard arrows) must also have a clear visual focus indicator when they receive focus, otherwise keyboard users might not realize the region is focused.
**Action:** Add `focus-visible:ring-2` (and associated focus styling classes) to scrollable containers with `tabIndex={0}` to provide clear visual feedback.

## 2026-04-14 - Empty State Discoverability

**Learning:** Using simple, plain text to indicate an empty state (e.g., "No assets detected") can be easily missed by users scanning the UI, and doesn't clearly guide them on what to do next.
**Action:** Use visually distinct empty states with a faded icon, a clear title, and a helpful call-to-action (e.g., "Explore the area to find items.") to make empty states more recognizable and actionable.

## 2024-05-24 - Screen Reader Discoverability on Disabled Lists

**Learning:** Found that when `aria-disabled` is used on lists of components (e.g. inventory items) instead of `disabled` so that focus order is preserved, the screen reader doesn't naturally understand why the item is disabled even if generic help text exists somewhere on the page.
**Action:** Always manually link contextual reasoning (like "Selection limit reached") directly to the `aria-disabled` list item using `aria-describedby` pointing to an `sr-only` element, and providing a `title` attribute as well for visual pointers.

## 2024-05-15 - Add aria-hidden to decorative icons
**Learning:** Screen readers announce decorative icons in UI components redundantly, causing auditory clutter.
**Action:** When creating icon-only buttons or placing decorative icons next to text, explicitly add `aria-hidden="true"` to the icon elements.
