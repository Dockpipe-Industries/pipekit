# Validation

CI calls the organization’s [source language policy](https://github.com/Dockpipe-Industries/.github/pull/28)
with `PipeLang, PipeView`. It checks tracked filenames, including build files.
Data, documentation and unknown extensions pass. The check cannot identify
disguised source. Keep workflow steps limited to setup and validation.

The shared file check rejects compiled binaries, vendored dependency
directories, archives (including ZIP containers) and Git blobs larger than
10 MiB. It inspects names and file headers without extracting archives.
Keep dependencies in manifests and lockfiles. The limit applies to the
tracked pointer for Git LFS files.

Check each package against [the layout](../packages/README.md). CI checks
for links, embedded dependencies, case collisions, missing files and invalid
manifest JSON. It verifies the pinned SDK release, platform archive and
installed manifest before checking entries under each package's `src/`.
Use the same commands from [the platform job](../.github/workflows/ci-platform.yml)
for local qualification.
The manual source archive workflow runs qualification first. It never publishes.

Linux and Windows run on x64 and ARM64. macOS runs on ARM64 with Intel on
staging and master. PipeKit uses GitHub-hosted runners. Required checks are
`test`, `test-windows`, `PipeLang source policy` and `CodeQL (Actions)`.

The required source policy also checks the [agent index](agents/index.yaml).
Use schema 1, unique task names and a nonempty list of tracked Markdown files
per task. Paths start at the repository root. Keep AGENTS.md linked to the
index. Reviewers still check the meaning and completeness of each route.

PipeKit also rejects common script filenames and inline scripting patterns
in view and web assets. This lexical check cannot prove rendered output is
safe. Test final HTML, resource requests and native behavior for each control.
The shared filename classifier uses tooling on the hosted CI runner only.

## Installed settings consumer

The platform job checks Filament with the pinned release. The managed view
compiler and signed asset support are in [PipeLang #308](https://github.com/Dockpipe-Industries/pipelang/pull/308).
Use its [settings workflow](https://github.com/Dockpipe-Industries/pipelang/tree/codex/pipeview-button/examples/pipeview-settings)
with a clean copy of this package and the matching installed candidate SDK.
Keep release descriptors and temporary registry keys outside this checkout.

For the shared stylesheet candidate, use a matching SDK with native
`.pstyle` support in both the compiler and package client. In a disposable
copy, pack the controls and verify that the descriptor lists
`Forms/Filament.pstyle` exactly once with its source digest. The pinned
release predates this change. Keep its lock unchanged.

Compile each settings view with both Controls formats. Compare the generated
native headers with the inline package for both Filament and Desktop. Change a
palette token in the unpackaged source and rebuild to check that both formats
pick it up. Changing the restored sheet without repacking must instead fail
digest verification. Remove the sheet and confirm no adapter is generated.

The workflow runs tests/Controls.pipe against an offline install, checks
theme selection and cancellation, rejects a modified view and builds the
server from the reviewed lock. Run the separate Xvfb, isolated Plasma Wayland and Chromium tests
there for actual input. Source CI alone cannot establish those results.
No release should use the local rehearsal registry or its test identities.

The six-platform model SDK predates direct C++ emission. The Linux x64 job
also verifies the pinned interop SDK and emits every Desktop entry separately.
The generated sources require native host callbacks for linking. Translation
alone does not establish a host ABI, input or accessibility conformance.

## Native frame comparison

The Native Filament parity workflow uses the last inline PipeKit revision
as the baseline. It exports the Settings model and the PipeLang painter
with a verified Linux SDK. Each comparison host builds the pinned candidate
view compiler and compiles the portable painter, generated adapter and
`tests/FilamentFrames.pipe` for its own architecture. This test supplies
an offscreen Cairo surface in place of the display transport.

The two view formats must produce identical native headers. The workflow
compares both generations on the same machine at 380 and 900 pixels in
light and dark appearances for Filament and Desktop. Inspect the per-host
PNG artifacts for rendering defects. Same-host equality does not assert
that different operating systems rasterize fonts identically. The test
drives the native PipeView input function before painting. It checks Tab,
reverse traversal, jump-link focus restoration, and a press followed by
focus loss and release. This is deterministic host input, excluding the
window manager, OS event transport and physical input devices.

Replace the pinned candidate compiler with its released SDK after the
PipeLang stack lands. Keep the inline baseline pinned for regression checks.

## Browser rule verification

Follow [the stylesheet guide](agents/core/form-styles.md) when changing a
theme. Both form syntaxes must generate the same compatibility methods.
The shared sheet requires the form rule compiler from
[PipeLang #436](https://github.com/Dockpipe-Industries/pipelang/pull/436).
Keep the package on hold until the installed SDK includes this contract.
Verify native frames and the HTML export independently.
