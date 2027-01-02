# Virtual canvas geometry

[Canvas #17](https://github.com/Dockpipe-Industries/pipekit/issues/17) starts
with two managed types in `PipeKit.Controls`. No desktop callback, music
model or graphics API is required for geometry. Use two axes per viewport.
Share the horizontal axis with a ruler and the vertical axis with row headers
when their spans match. For panes of different widths, pass the same desired
absolute offset to each axis and let each clamp independently.

```pipe
import PipeKit.Controls;

var columns = new CanvasAxis();
if (!columns.Configure(1000000, 16, 1920))
    return Result<void,string>.Failure("invalid horizontal extent");
columns.ScrollTo(33);
int first = columns.First();
int limit = columns.End();
int column = columns.Hit(0);
```

The first cell is 2 and starts at -1. The exclusive end is 123. Hit testing
rejects pixels outside the viewport and blank space beyond the last cell.
Visit only the half-open interval on each axis. An empty span visits nothing.
The bounds are one million cells, 1024 logical pixels per cell and 65536
pixels per viewport. Convert both clipped edges with `DeviceEdge` at the
same scale. Adjacent rectangles then share an identical device boundary.
The host supplies logical pointer coordinates. Scroll offsets and snap
intervals are logical pixels. Zoom changes the pitch around a valid hit,
rounding to the closest pixel within that cell before edge clamping.

## Interaction

1. On a successful host capture, pass the pointer ID and both hit indices
   to `CanvasGesture.Begin`. If the gesture rejects it, release the new
   host capture. Reserve the current selection until commit.
2. Call `Move` for that pointer. Test only visible cells with `Contains`.
   Apply `ColumnsMoved` and `RowsMoved` to the original geometry when
   previewing a drag or resize. `Additive` records the initial modifier.
3. On matching pointer up, read the preview and commit only if `End`
   succeeds. On Escape, blur or capture loss, call `End` without committing.
   Release host capture and restore focus. `Reveal` scrolls a keyboard
   destination into view without requiring a pointer.

## Scope and verification

The Linux x64 job in [ci-platform.yml](../../.github/workflows/ci-platform.yml)
builds [CanvasTests.pipe](../../packages/PipeKit.Controls/tests/CanvasTests.pipe)
with a verified SDK and the upstream link staging helper. Its 100 viewport
updates sample a million by a million logical grid without allocating cells.
At 1920 × 1080 and pitches 16 × 24 it admits at most 121 × 46 candidate
cells. It checks rejection, edge clamping, zoom, snap, fractional scaling,
keyboard reveal, competing pointers, reverse selection and cancellation.
The timed batch runs the executable 100 times. Process time includes startup
and does not measure frame latency. Peak RSS includes the supervising shell.

| Surface | Available | Remaining work |
| --- | --- | --- |
| Native | Managed geometry and gesture state | Painting, damage, capture delivery, input-to-present profiling |
| Embedded | Same host-independent model | Focus transfer, surface loss and synchronization under real input |
| Mobile | No qualified gesture host | Touch, orientation and compact layout |
| Script-free HTML | No live drawing claim | Semantic object list, forms for edits and static preview |

Track the [PipeView host contract](https://github.com/Dockpipe-Industries/pipelang/issues/434)
before binding these types to rendering. A visible preview needs clipped
layers, damage for both old and new bounds, focus restoration, an accessible
alternative and real frame comparisons. The existing Filament snapshots
exercise forms only.
