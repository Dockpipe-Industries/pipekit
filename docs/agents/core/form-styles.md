# Editing form styles

Edit `packages/PipeKit.Controls/src/Forms/Filament.pstyle` and keep the
.pview and .pxml forwarding references identical. Share palette roles across
renderers. Keep keyboard outlines and forced-color overrides in the HTML
section. Avoid a second color table in host code.

## Compatibility export

The standalone Filament API predates generated form adapters. It must work
without a consuming app's model or generated source. Use the HTML backend
of the native view compiler with the updated sheet and Settings fixture
described in the Filament parity workflow. From its JSON result, extract
the generated block with

```sh
jq -er 'select(.ok) | .pipe_source' response.json |
  sed -n '/Begin generated form styles/,/End generated form styles/p'
```

Replace that entire marked block in `src/FilamentStyles.pipe` under the
controls package. Never edit those methods by hand. The parity workflow
compares the output byte for byte with both form syntaxes and families.
Use a matching verified SDK for release qualification. Candidate compiler
comparisons alone cannot clear the release hold.

Check explicit light and dark selection as well as system preference.
Exercise visible focus, forced colors and both narrow and wide forms.
Keep the selected methods and palette together in the document head.
