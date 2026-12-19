# Component acceptance

Describe the user action first. Choose a native element and document the
state owner, submitted values and behavior on refresh and Back. Use a link
for navigation and a button for an action. Provide visible names and hints.
Keep focus order consistent with reading order. Associate errors with fields.

Check keyboard-only use, visible focus, screen reader announcements, 200%
zoom, narrow screens, RTL, forced colors and reduced motion. Include long
translated labels and two instances on one page. Test hostile text, URLs,
attribute values and duplicate IDs. Check the rendered response with scripts
blocked and inspect requests for unexpected assets. No client code is allowed.

Record browser and assistive technology versions, failed cases and fallbacks.
If a native behavior varies by browser, document the minimum experience and
a usable alternative. Keep speculative interactions out of the stable API.
