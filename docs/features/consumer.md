# Concurrent PipeKit development

Use `PipeKit.Controls@0.1.5` with publisher `pipekit` for the **local
rehearsal**. There is no published release. Do not invent a registry lock or
use these test identities for publication. Keep the project manifest, lock,
approved key and rollback floor from the same signed development graph.

| Revision | Use |
| --- | --- |
| [#26](https://github.com/Dockpipe-Industries/pipekit/pull/26) at `9618e718` | Inline styles and the eleven direct desktop entries |
| [#28](https://github.com/Dockpipe-Industries/pipekit/pull/28) | Shared Filament sheet, requires [PipeLang #431](https://github.com/Dockpipe-Industries/pipelang/pull/431) and a matching package client |
| [Canvas #17](https://github.com/Dockpipe-Industries/pipekit/issues/17) | Development-only managed [geometry and gestures](canvas.md) |

The independent Linux x64 smoke test used SDK
`sdk-dev-e25c0648d9012563111c68e0df4329826d5862bb`, installed manifest
`b9fb9e1f36b1ed4f991fc5232aa090bd919f7ee39ef982ed26d89bbd269a8927`.
The older `d84947c` model SDK does not include this native package client.
The SDK in the signed source graph must match the development package.
Stage a **private copy** using the same SDK for both the rehearsal package
and consumer before signing and resolving. Do not edit source or host pins
in existing reviewed projects. Use the upstream
[package rehearsal](https://github.com/Dockpipe-Industries/pipelang/blob/e25c0648d9012563111c68e0df4329826d5862bb/workflows/packages/assets/scripts/settings.sh)
as the local registry example, substituting the candidate version.

## Local selection

After an ordinary, cold signed install, save this beside the independent
consumer's manifest as an ignored `pipelang.local.json`.

```json
{
  "protocol": "pipelang.packages.local.v1",
  "overrides": [
    {
      "identity": "PipeKit.Controls@0.1.5",
      "publisher": "pipekit",
      "path": "../controls-development"
    }
  ]
}
```

The released local client accepts a flat source directory only. For managed
experiments, use a private directory at that path with the matching
`pipelang.json` and the top-level managed files in `src/`, including
`Filament.pipe`, `CanvasAxis.pipe` and `CanvasGesture.pipe`. This is a
snapshot. Refresh it after edits. A nested checkout returns
`package.unsafe_entry`. Do not flatten imports in a product or treat the
snapshot as the signed package. Track full override support in
[PipeLang #433](https://github.com/Dockpipe-Industries/pipelang/issues/433).

Run `pipelang package install --local --offline` with the same cache as the
cold install. Pass `--local --offline` again to the managed build and write
the executable below `.pipelang/local/bin/`. Check the selected identity,
publisher, path and lock hash in `.pipelang/local/restore/install.receipt.json`.
The [native smoke entry](../../packages/PipeKit.Controls/tests/Controls.pipe)
uses `import PipeKit.Controls;` and `ControlsTests.Checks.Run`.
The canvas test entry is `CanvasTests.Checks.Run`.

Use ordinary signed restore and `pipelang bindings` for the nested form
libraries. The package [README](../../packages/PipeKit.Controls/README.md)
shows both imports. Keep `--local`, local manifests, private keys, caches
and test registries out of CI and releases. A normal build ignores the
override. Recheck the locked install offline and verify that changed cached
sources fail before relying on a new graph.
