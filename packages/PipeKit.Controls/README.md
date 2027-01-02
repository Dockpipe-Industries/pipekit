# PipeKit.Controls

Reusable PipeView declarations for small settings forms. Version 0.1.5 is a
development candidate. It uses the managed bindings and component support
in [PipeLang #308](https://github.com/Dockpipe-Industries/pipelang/pull/308).
There is no published registry release.

After restoring the signed package, import its declarations by library name
and relative path. Use a public model with a Name string, a Message string,
an Updates bool and synchronous void methods with matching argument types.

```
use Kit from "PipeKit.Controls/Forms/Controls.pxml";
view Profile(model: Settings) theme(light: Kit.FilamentLight, dark: Kit.FilamentDark) {
    Column(id: "profile") {
        Kit.Field(id: "name", caption: "Display name", text: bind model.Name, edit: model.SetName, feedback: "message");
        Kit.Checkbox(id: "news", caption: "Email updates", checked: bind model.Updates, toggle: model.SetUpdates);
        Kit.Action(id: "save", caption: "Save", invoke: model.Save);
        Kit.AlternateAction(id: "cancel", caption: "Cancel", invoke: model.Cancel);
        Kit.Feedback(id: "message", message: bind model.Message);
        Kit.JumpLink(id: "edit", caption: "Edit name", destination: "name");
    }
}
```

| Control | Native | Script-free HTML |
| --- | --- | --- |
| Action and AlternateAction | Primary and secondary activation | Submit buttons with distinct action IDs |
| JumpLink | Move focus to a field or checkbox | Local fragment navigation to the editor |
| Field | Label and up to 40 printable ASCII characters | Label, length limit and feedback association |
| Checkbox | Focusable toggle | Named native checkbox |
| Feedback | Bound status text | Live status output |

JumpLink only accepts a declared editor ID. The compiler rejects URLs and
duplicate IDs. Apps own draft and saved values, validation and navigation
policy. Keep field setters free of irreversible effects because a submit
delivers the whole draft. The HTML host owns refresh and Back behavior.
The settings consumer uses POST, redirect and GET with session receipts.

An XML consumer imports the same asset with
`<Use alias="Kit" from="PipeKit.Controls/Forms/Controls.pview"/>`
before the root control. Set `light="Kit.FilamentLight"` and
`dark="Kit.FilamentDark"` on View. The
[paired settings views](https://github.com/Dockpipe-Industries/pipelang/tree/codex/pipeview-button/examples/pipeview-settings)
exercise the same model, actions and themes through both source formats.

Both `Forms/Controls.pview` and `Forms/Controls.pxml` forward
`Forms/Filament.pstyle`. Edit the Filament and Desktop palettes there once.
Existing `Kit.FilamentLight` and `Kit.FilamentDark` references continue to work.
Either view format can import either library. For palettes alone, import
`PipeKit.Controls/Forms/Filament.pstyle` directly with the same alias.
Build this candidate with a PipeLang SDK and package client supporting
`.pstyle`. Include the sheet in the verified package inventory before release.
Older SDKs must stay on the earlier inline package. The view compiler
checks the colors and supplies the selected pair to both backends. Native
follows the XDG Settings portal on Linux Wayland and X11. Without an explicit portal
preference it checks GNOME color-scheme, then defaults to light. Use
--theme=light or --theme=dark to override both providers.

For HTML, place `ProfileAdapter.Layout()`, `ProfileAdapter.Palette()` and
`ProfileAdapter.SystemStyles()` in that order in the page style element.
Use `LightStyles()` or `DarkStyles()` instead for a fixed preference.
The final method supplies the rules. Include it once.

Older hosts can keep `Filament.Automatic()` or `Filament.Select` in that
last position. The wrapper uses a generated copy of the compiler methods
for consumers that do not have an adapter. The stylesheet owns all authored
rules, including the keyboard outline and forced-color treatment.
Filament.Select accepts system, light or dark. Without the
generated palette the stylesheet falls back to browser system colors.
The styles require no assets or client runtime. Desktop hosts provide the
graphics surface, input and font APIs. Hybrid rendering, screen reader
qualification, IME and mobile platform integration remain open.

## Desktop surfaces

Choose DesktopLight and DesktopDark together in the view theme to opt into
the desktop colors. FilamentLight and FilamentDark retain their original values.

The Desktop directory supplies seven synchronous PipeLang controls. Generate each
entry with the native application compiler and link it to a KitCanvas provider.
The caller owns a borrowed canvas for the duration of one call. The renderer
never retains pointers, performs I/O or starts background tasks. Return 0
indicates success, 2 invalid input and negative codes a runtime error.
Callers cancel between frames. Only commit diff output after a successful call.

* Control renders buttons, selectors, search fields, tabs and statistic cards through KitCaption.
* MatrixGrid virtualizes a fixed-pitch viewport in two dimensions. KitVisit
  receives each visible cell including partial edge cells.
* StatusCell accepts dot, check, cross, dash, clock or diamond (0 through 5)
  and independent hover and selection flags. Its logical size is 24 by 24.
* TreeGrid draws a row with hierarchy depth, branch state, focus and text.
* Heatmap maps a normalized observation to a tint, a bar and a text label.
* LogViewer renders a visible line with severity, optional gutter and selection.
* DiffViewer compares two sequences through KitMetric and emits remove/add
  operations with one-line lookahead. It does not compute a minimal edit script.

The host maps inks 0 through 4 to background, foreground, data accent,
interaction accent and secondary foreground. KitBox and KitLine use logical
pixels. KitText draws the supplied label (slot 0) or gutter (slot 1) between
two horizontal offsets. KitFloorRatio and KitLeadingOffset return the
nonnegative quotient and negated remainder for a positive pitch.

Panel draws cards, popovers, scrims, window gradients and log wells through
KitGradient and KitBox. GridBand renders the header, column, row, cell,
scroll thumb and empty state for MatrixGrid. KitMark delegates to StatusCell.
The host maps inks 5–10 to the form border and fills, 11–19 to the panel
palette and 20–24 to grid colors. Geometry is expressed in logical pixels.

GridViewport places frozen headers and scroll thumbs and delegates visible
data cells to the host. SummaryCard renders compact activity using a projected
model. These entries are additive. Existing XML and PipeView imports retain
their paths. A desktop consumer must implement the canvas and frame callbacks
declared by the entries. The host owns input and accessibility. Rendering a
row or cell does not by itself provide keyboard or screen reader support.

For a native SDK check, run the following from the package directory using
the installed SDK, its matching target and a new output directory.

```sh
set -e
for file in src/Desktop/*.pipe; do
    control=$(basename "$file" .pipe)
    "$SDK/share/pipelang-model/native-application/pipelang-objectc" \
        --source "$PWD/$file" --entry "PipeKit.Desktop.$control.Render" \
        --target "$TARGET" --c-interop-emit-cxx --c-interop-symbol "kit_$control" \
        --profile release --output "$OUT/$control.cpp"
done
```

An empty viewport visits no cells. Minimum scrollbar sizes are clamped to
the available track, including when only a single logical pixel is visible.
A negative mark means missing status. List captions and selection remain
visible for those rows.

## Managed canvas development

Import `PipeKit.Controls` to use the development-only `CanvasAxis` and
`CanvasGesture` types. See the [consumer guide](../../docs/features/consumer.md)
and [canvas contract](../../docs/features/canvas.md). These are additive
unreleased APIs. Keep existing releases immutable and assign the next source
version before publishing. Do not upgrade an existing lock to a local graph.

## Theme preference

Use `PipeKit.Controls.ThemePreference` for settings and component APIs.
`System` follows the host. `Light` and `Dark` request a fixed appearance.
Keep the requested preference when the host appearance changes.
Use `Filament.Styles(ThemePreference.System)` for the HTML rules.
`Filament.ParsePreference` validates stored text. The existing
`Filament.Select` also accepts text and preserves cancellation.
