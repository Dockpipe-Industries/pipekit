# Proposed control matrix

Use the [Angular Material inventory](https://material.angular.dev/components/categories)
and [CDK](https://material.angular.dev/cdk/categories) as a checklist of user
tasks. PipeKit has no Angular dependency. The table is a roadmap. No parity or
general browser support has been established.

[Controls 0.1.0](../../packages/PipeKit.Controls) covers form actions, an
in-page link to an editor, labelled text, checkboxes and status feedback.
The settings example exercises Tab and Shift+Tab, keyboard and pointer
activation, validation and rollback in X11 and script-free Chromium.
The browser also exercises touch navigation. External navigation, IME,
assistive technology and mobile OS behavior remain unqualified.

| Area | Reference controls | PipeKit starting point | Decision to test |
| --- | --- | --- | --- |
| Foundations | Core, Icon, Divider, Badge | Filament tokens, inert SVG, rules, text counts | Decorative versus labelled icons and counts |
| Page structure | Card, Grid list, List, Toolbar | Sections, CSS grid, lists, grouped actions | Narrow layout, long translations, focus order |
| Navigation | Sidenav, Tabs, Menu, Expansion panel, Tree | Nav links with current page, details, nested lists | URL state versus in-page disclosure. No ARIA tree, tablist or application menu yet |
| Fields | Form field, Input, Select, Checkbox, Radio button | Labels, hints, native controls, fieldsets, error summary | Rejected submission retains safe values and announces errors |
| Choices | Button, Button toggle, Slide toggle, Slider, Chips | Buttons, styled radios and checkboxes, range, removable filter forms | Apply explicitly or submit a dedicated action. No live slider readout promised |
| Discovery | Autocomplete, Datepicker, Timepicker | Datalist for local suggestions, GET search, date and time inputs | Locale, timezone and a plain fallback. Remote typeahead deferred |
| Data | Table, Sort header, Paginator | Caption, scoped headers, sort links, GET paging | Stable order, preserved filters, empty and out-of-range pages |
| Workflow | Stepper | Ordered progress links and validated server forms | Back, refresh, retry and error recovery |
| Feedback | Progress bar, Progress spinner, Snackbar, Tooltip | Native progress, status page, persistent messages, inline hints | Manual refresh for long jobs. Avoid transient or hover-only information |
| Overlays | Dialog, Bottom sheet | Confirmation page first, evaluate declarative dialog controls | Prove focus entry, dismissal, return and fallback before adoption |
| Motion | Ripples | CSS pressed and focus states | Decide whether additional motion has a purpose |

## CDK questions

Start with accessibility, direction, responsive layout, form text and reusable
rendering tests. Evaluate collections, coercion and platform differences
through typed inputs and browser fixtures. Use pagination for large lists,
move buttons for reordering and selectable code for copying. Defer virtual
scrolling, drag gestures, clipboard automation, observers and dynamic portals
until there is a demonstrated zero-script path. Test native listboxes and
disclosures before designing custom selection or accordion behavior.

## Review with a product page

1. Should the documentation version switcher link to matching pages or use
   an explicit Apply button? What happens when a page has no older version?
2. Which components need both static and server-backed variants? Decide
   whether selection belongs in a URL, a form or a native disclosure.
3. Which Angular Material pain points should we avoid in labels, validation,
   density and theming? Start Filament with semantic CSS variables. Add a
   separate Veneer layer only if a second theme demonstrates a need.

## Native development

The [consumer guide](consumer.md) records SDK compatibility and signed versus
local selection. [Canvas geometry](canvas.md) is the first part of #17.
Track dockable workspaces in #29 and precision controls in #30 under #23.
