# PipeKit.Controls

Reusable PipeView declarations for small settings forms. Version 0.1.0 is a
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

Both Forms/Controls.pview and Forms/Controls.pxml declare the same styles
and components. Either view format can import either file. The view compiler
checks the colors and supplies the selected pair to both backends. Native
follows the XDG Settings portal on Linux Wayland and X11. Without an explicit portal
preference it checks GNOME color-scheme, then defaults to light. Use
--theme=light or --theme=dark to override both providers.

Import PipeKit.Controls and the generated adapter in the HTML host. Place
ProfileAdapter.Palette() followed by Filament.Automatic() inside the page
style element. Filament.Select accepts system, light or dark. Without the
generated palette the stylesheet falls back to browser system colors.
The styles require no assets or client runtime. Desktop hosts provide the
graphics surface, input and font APIs. Hybrid rendering, screen reader
qualification, IME and mobile platform integration remain open.

## Theme preference

Use `PipeKit.Controls.ThemePreference` for settings and component APIs.
`System` follows the host. `Light` and `Dark` request a fixed appearance.
Keep the requested preference when the host appearance changes.
Use `Filament.Styles(ThemePreference.System)` for the HTML rules.
`Filament.ParsePreference` validates stored text. The existing
`Filament.Select` also accepts text and preserves cancellation.
