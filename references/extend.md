<!-- From BATIQ's docs/AGENT_SKILL_EXTEND.md and docs/EXTENSIONS.md. Needs a
BATIQ whose `initialize` lists `changes.submit` in `capabilities` and whose
`extension_api` is 1.1 or newer; older builds cannot take extension nodes. -->

# Extend BATIQ: make a node

You can give BATIQ new nodes. You never install anything yourself: you build
an **extension**, check it, and **submit it as a change set**. The user
accepts it in BATIQ (a notice appears, and Settings > Extensions > Agent
changes lists it), and can roll it back with one click. Never copy files
into BATIQ's extensions folder, and never edit BATIQ's own files.

Check first that this BATIQ can take change sets: in `initialize`'s reply,
`capabilities` is an object of `true`/`false` values, and
`capabilities["changes.submit"]` must be `true`.

## 1. Nodes are Rust; everything else is Python

A node is a **Rust sidecar**: a program BATIQ compiles itself against its own
engine and runs in a process of its own, so a crash never takes BATIQ down.
Build the node **from BATIQ's own nodes** (Read, Transform, Merge, Blur,
CC...) evaluated on BATIQ's GPU engine, not from pixel loops: the results
match BATIQ to the bit, and a frame takes well under a second.

There is no Python node. A `[worker]` without a Rust crate is refused, and
`extensions.list` says why: *"nodes are written in Rust: a [worker] needs
`rust`, the sidecar crate's folder (Python belongs in [python])"*. Python
is for the rest: menu items, dialogs and pipeline tools are a Python module
in the same extension (`[python]`, see `docs/EXTENSIONS.md` in the BATIQ
repository), not a node. A node that needs a model's weights can fetch them
once with `[worker] setup`, which may use `{python}` (BATIQ's own Python);
the node itself still runs in Rust.

## 2. What an extension is

A folder with a `batiq-extension.toml`, a `Cargo.toml` and the program in
`src/main.rs`. This one, Soft Glow, blurs the image, tints it with a colour
control and adds it back: Blur → CC → Merge (Plus), all BATIQ's own nodes.
It was built, rendered and checked with `batiq-headless` exactly as below.

```toml
# batiq-extension.toml
schema_version = 1
id = "soft-glow"               # 2-64 lowercase letters, digits, "-"; never rename
name = "Soft Glow"
version = "0.1.0"              # semver: three numbers
tagline = "Adds a tinted glow to the bright parts of an image."
authors = ["Claude"]            # who made it
license = "MIT"
api = "1.1"

[worker]
rust = "."                              # the crate, relative to this folder
command = ["{build}/soft-glow{exe}"]   # exactly the program the crate builds

[[nodes]]
id = "glow"                    # saved in projects: never rename
name = "Soft Glow"
category = "Agent nodes"       # palette heading
tagline = "Blurs the image, tints it and adds it back."
inputs = ["src"]               # 1-8 input labels, the first the main one

[[nodes.controls]]
id = "size"
label = "Size"
type = "number"
default = 20.0
min = 0.0
max = 500.0

[[nodes.controls]]
id = "amount"
label = "Amount"
type = "number"
default = 0.5
min = 0.0
max = 4.0

[[nodes.controls]]
id = "tint"
label = "Tint"
type = "color"
default = [1.0, 0.8, 0.6]
```

```toml
# Cargo.toml
[package]
name = "soft-glow"             # the program's name: matches {build}/soft-glow{exe}
version = "0.1.0"
edition = "2024"

[dependencies]
batiq = "*"          # BATIQ points these at its own engine when it builds
batiq-plugin = "*"
serde_json = "1"

[workspace]          # its own build, outside BATIQ's
```

`command` must be exactly `{build}/<the crate's name>{exe}`: no other path,
no `{python}`. Unknown keys in the manifest are an error, so a misspelling
shows up in `extensions.list` rather than being ignored.

Control types: `number` (`default`, `min`, `max`, animatable), `integer`
(`default`, `min`, `max`), `toggle`, `choice` (`options = ["a", "b"]`),
`text`, `path`, and `color` (`default = [1.0, 0.5, 0.2]`: scene-linear RGB,
never clamped, above 1 is light; each channel animatable). Any control
takes a `tooltip`.

```rust
// src/main.rs
use batiq::graph::{NodeGraph, NodeKind, ProjectSettings};
use batiq::image_frame::{BlendMode, FrameMetadata, ImageFrame};
use batiq_plugin::{Frame, RenderContext, Worker};
use std::collections::HashMap;
use std::sync::Arc;

/// A plugin Frame as BATIQ's engine holds it, in place and colourspace.
fn to_engine(frame: &Frame, working_space: &str) -> ImageFrame {
    let space = if frame.color_space.is_empty() { working_space } else { &frame.color_space };
    let mut image = ImageFrame::new(
        frame.width,
        frame.height,
        frame.pixels.clone(),
        FrameMetadata {
            source: "sidecar input".into(),
            frame_number: 1,
            color_space: space.into(),
            channels: vec![],
            layers: vec![],
            cryptomatte: None,
        },
    );
    let [x, y, _, _] = frame.data_window;
    let [dx, dy, dw, dh] = frame.display_window;
    image.format.data_min = [x as i32, y as i32];
    image.format.display_min = [dx as i32, dy as i32];
    image.format.display_size = [dw as u32, dh as u32];
    image.format.pixel_aspect = frame.pixel_aspect as _;
    image.alpha_premultiplied = frame.premultiplied;
    image
}

/// The engine's result back as a plugin Frame, windows and colourspace kept.
fn from_engine(image: &ImageFrame, like: &Frame) -> Frame {
    let mut out = like.blank();
    out.width = image.width;
    out.height = image.height;
    out.pixels = image.pixels.to_vec();
    out.color_space = image.metadata.color_space.clone();
    out.premultiplied = image.alpha_premultiplied;
    out.display_window = [
        i64::from(image.format.display_min[0]),
        i64::from(image.format.display_min[1]),
        i64::from(image.format.display_size[0]),
        i64::from(image.format.display_size[1]),
    ];
    out.data_window = [
        i64::from(image.format.data_min[0]),
        i64::from(image.format.data_min[1]),
        i64::from(image.width),
        i64::from(image.height),
    ];
    out
}

fn glow(cx: &RenderContext<'_>, engine: &batiq::gpu_fx::GpuFxEngine) -> Result<Frame, String> {
    let src = cx.input_named("src").ok_or("connect an image to src")?;
    let size = cx.number("size").unwrap_or(20.0) * cx.render_scale; // pixels scale with proxy
    let amount = cx.number("amount").unwrap_or(0.5) as f32;
    let [r, g, b] = cx.color("tint").unwrap_or([1.0, 1.0, 1.0]).map(|v| v as f32);

    // BATIQ's own colour: its OCIO config and working space.
    let working = cx.color["working_space"].as_str().unwrap_or("ACEScg").to_owned();
    let mut graph = NodeGraph::default();
    if !cx.color["config"].is_null() {
        graph.ocio = serde_json::from_value(cx.color["config"].clone())
            .map_err(|error| format!("cannot read BATIQ's colour config: {error}"))?;
    }
    let mut project = ProjectSettings {
        width: src.width,
        height: src.height,
        frame_range: [1, 1],
        ..ProjectSettings::default()
    };
    if let Some(space) = batiq::color::ColorSpace::from_label(&working) {
        project.working_space = space;
    }

    let read = graph.add_node_with_project(NodeKind::Read, [0.0, 0.0], project.clone());
    let blur = graph.add_node(NodeKind::Blur, [200.0, 0.0]);
    graph.node_mut(blur).unwrap().params.blur_size = size.min(512.0) as f32;
    let cc = graph.add_node(NodeKind::CC, [400.0, 0.0]);
    graph.node_mut(cc).unwrap().params.grade_gain = [r, g, b, 1.0];
    let merge = graph.add_node(NodeKind::Merge, [600.0, 0.0]);
    {
        let params = &mut graph.node_mut(merge).unwrap().params;
        params.blend_mode = BlendMode::Plus;
        params.mix = amount; // Plus with mix: B + A * mix
    }
    graph.connect(read, blur, 0);
    graph.connect(blur, cc, 0);
    graph.connect(cc, merge, 0); // A: the glow
    graph.connect(read, merge, 1); // B: the original
    graph.set_viewer(1, merge);

    let input = Arc::new(to_engine(src, &working));
    let reads = HashMap::from([(read, input.clone())]);
    let result = graph.process_at_frame_scaled_with_executor_deferred_for_project_and_reads(
        input, 1, 1.0, engine, project, &reads, None,
    );
    let image = match &result.gpu_frame {
        Some(gpu) => gpu.request_readback().resolve(&result.image)?,
        None => (*result.image).clone(),
    };
    if let Some(error) = result.node_error {
        return Err(error);
    }
    Ok(from_engine(&image, src))
}

fn main() {
    let engine = batiq::gpu_fx::offscreen_engine().expect("the sidecar needs a GPU");
    Worker::new().node("glow", move |cx| glow(cx, &engine)).run();
}
```

Keep `to_engine` and `from_engine` as they are in any node you write: they
carry each image's place (data and display windows), alpha and colourspace
across. A bigger example, with up to 8 inputs, is `sdk/examples/rust-sidecar`
in the BATIQ repository (a ContactSheet: Read → Transform → Merge per input
over a Solid).

In the program, `cx.input(0)` (or `cx.input_named("src")`) is a `Frame` or
`None`; `cx.number("size")`, `cx.toggle(...)`, `cx.text(...)` and
`cx.color("tint")` (`[r, g, b]`) read controls, already within their ranges
and at this frame's value when keyed; `cx.render_scale` is the proxy scale
(1 at full size: scale any distance in pixels by it); `cx.color` (the field,
not the method) holds the project's `working_space` and OCIO `config`;
`cx.frame` is the frame number. A `Frame`'s `pixels` cover its
`data_window`, row 0 at the **top**, `[R, G, B, A]` floats per pixel;
`display_window` is the image's canvas. Pixels are scene-linear and
premultiplied by default: values above 1 are normal, don't clamp them unless
that is the point. Return `Err` with a clear message to report a problem;
BATIQ shows it on the node.

The engine's names you will need most (on `NodeGraph` and `NodeParams`;
`src/graph/params.rs` in the BATIQ repository has every field):

| What | How |
| --- | --- |
| Add a node | `graph.add_node(NodeKind::Transform, [x, y])` returns its id; the first node uses `add_node_with_project(kind, [x, y], project)` |
| Wire | `graph.connect(from, to, input)`: `from` feeds input `input` of `to` |
| Feed an input frame | a `NodeKind::Read` whose id maps to the frame in the `reads` map |
| Show the result | `graph.set_viewer(1, node)` |
| Transform | `translate`, `transform_scale` (each `[x, y]`), `transform_rotation`, `transform_pivot` (0-1 of the canvas, Y down) |
| Blur | `blur_size` (at most 512 px per Blur: chain Blurs for more), `blur_filter` |
| Merge | input 0 is A, 1 is B; `blend_mode` (`BlendMode::Over`, `Plus`…), `mix`; Plus with mix is B + A·mix |
| CC (`NodeKind::CC`) | `grade_gain`, `grade_lift`, `grade_gamma` (each `[r, g, b, a]`), `grade_offset`, `grade_contrast`; `channels` defaults to RGB only, so set `channels[3]` to touch alpha |
| Shuffle / Copy | `NodeKind::ChannelFlow`; input 0 Image, 1 Source; `channel_routes: [ChannelSource; 4]` for R, G, B, A, e.g. `[SourceRed, BaseGreen, BaseBlue, BaseAlpha]` |
| Solid | `solid_color` `[r, g, b, a]` |

Rules for sidecars:

- **Colour:** label your engine frames with each input's `color_space`,
  give the graph you build BATIQ's config (`graph.ocio`) and working space,
  and set `color_space` on the result. Pixels are 32-bit float both ways;
  never round them to 8 or 16 bits.
- **Size and position:** your result may be any size: set its `width`,
  `height` and windows.
- **Rust:** nothing needs installing. The first time, a released BATIQ
  downloads Rust from rust-lang.org and its own engine, ready-compiled for
  that version and machine (about 1 GB unpacked), with a progress bar on the
  node; both stay in BATIQ's data folder. `serde` (with `derive`) and
  `serde_json` are the engine's own copies. A development build of BATIQ
  uses the machine's own stable Rust instead.
- **Building:** BATIQ builds the crate the first time the node renders, and
  again when its source or BATIQ changes. After the first downloads, builds
  take seconds. A crate that does not compile fails its node with
  the compiler's message: read it, fix it, bump `version`, submit again.
- **Crashes** only fail the render that hit them; the sidecar starts again
  on the next one. Still, return an `Err` rather than panicking.

**Node contract.** Make the node behave like a built-in one:

- **Masked effects declare it:** an effect on its first input sets
  `mask = true` under `[[nodes]]` (and `api = "1.4"`). BATIQ adds the Mask
  input and mix and applies them after the worker returns. Do not declare a
  `mask` input or mask it yourself.
- **Colours use the colour control:** one `type = "color"` control with
  `default = [r, g, b]`, read with `cx.color(id)`; never three numbers.
- **Every control resets:** right-click gives "Reset to default"; give each
  control a sensible `default`.
- **Inputs are named like built-ins:** `src` for the picture an effect
  changes, `A` and `B` for merge-like nodes, `ref` for a reference.

## 3. Check it before you submit

Set `BATIQ_EXTENSION_PATH` to your extension's folder (or a folder holding
several) for every `batiq-headless` call while you test. `extensions.list`
must show it with `"problem": null` and its nodes and controls listed. Then
build a scratch project in an `edit_graph` batch (`new: true` and a scratch
`destination`). This one makes its own test image, a bright square on
black, so it needs no files:

```json
{"action": "create", "kind": "Solid", "name": "Bg"},
{"action": "set", "node": "Bg", "name": "solid_color", "value": [0.0, 0.0, 0.0, 1.0]},
{"action": "create", "kind": "Solid", "name": "Spot"},
{"action": "set", "node": "Spot", "name": "solid_color", "value": [4.0, 4.0, 4.0, 1.0]},
{"action": "create", "kind": "Transform", "name": "Small"},
{"action": "connect", "node": "Small", "source": "Spot"},
{"action": "set", "node": "Small", "name": "transform_scale", "value": [0.1, 0.1]},
{"action": "create", "kind": "Merge", "name": "Comp"},
{"action": "connect", "node": "Comp", "source": "Small"},
{"action": "connect", "node": "Comp", "input": 1, "source": "Bg"},
{"action": "create_extension_node", "extension": "soft-glow", "kind": "glow", "name": "Glow"},
{"action": "connect", "node": "Glow", "source": "Comp"},
{"action": "set", "node": "Glow", "name": "plugin.values.size", "value": 40},
{"action": "set", "node": "Glow", "name": "plugin.values.tint", "value": [1.0, 0.5, 0.25]},
{"action": "key", "node": "Glow", "property": {"PluginControl": "amount"}, "frame": 1, "value": 0.0},
{"action": "key", "node": "Glow", "property": {"PluginControl": "amount"}, "frame": 2, "value": 1.0},
{"action": "create", "kind": "Write", "name": "Out"},
{"action": "connect", "node": "Out", "source": "Glow"},
{"action": "set", "node": "Out", "name": "write_datatype", "value": "float"},
{"action": "set", "node": "Out", "name": "write_compression", "value": "none"},
{"action": "create", "kind": "Write", "name": "Src"},
{"action": "connect", "node": "Src", "source": "Comp"},
{"action": "set", "node": "Src", "name": "write_datatype", "value": "float"},
{"action": "set", "node": "Src", "name": "write_compression", "value": "none"}
```

A control's value is `plugin.values.<control id>`; it is checked against
the declaration (range, type, options, a control that exists). Number
controls animate as `{"PluginControl": "<control id>"}`, a colour's channels
as `{"PluginControl": "<id>.r"}` (`.g`, `.b`), and all are listed by
`{"action": "animatable", "node": "Glow"}`. Set a colour with `[r, g, b]`.
`$N` counts extension nodes like any other.

Render `Src` and `Out` (`render` with `write_node` and a scratch `output`)
and check the pixels against what the node should do. BATIQ's Python has
numpy but no image library, which is why the Writes above are uncompressed
float; read them with this. The file is not one block per channel: after
the header comes a table of line offsets, and each scanline is its own chunk
(line number, size, then that line of every channel, channels in
alphabetical order: A, B, G, R).

```python
import struct, numpy as np

def read_exr(path):
    """Uncompressed float scanline EXR -> {channel: (height, width) array}."""
    b = open(path, "rb").read()
    p, header = 8, {}
    while b[p]:
        e = b.index(0, p); name = b[p:e].decode(); p = e + 1
        e = b.index(0, p); p = e + 1
        size = struct.unpack_from("<i", b, p)[0]; p += 4
        header[name] = b[p:p + size]; p += size
    p += 1
    channels, c, q = [], header["channels"], 0
    while c[q]:
        e = c.index(0, q); channels.append(c[q:e].decode()); q = e + 17
    x0, y0, x1, y1 = struct.unpack("<4i", header["dataWindow"])
    w, h = x1 - x0 + 1, y1 - y0 + 1
    out = {n: np.zeros((h, w), np.float32) for n in channels}
    for offset in struct.unpack_from(f"<{h}Q", b, p):
        y = struct.unpack_from("<i", b, offset)[0]; q = offset + 8
        for n in channels:
            out[n][y - y0] = np.frombuffer(b, "<f4", w, q); q += 4 * w
    return out
```

Check at least: a neutral setting leaves the image unchanged, an extreme
one does what the request says, and how long a frame takes once built. For
Soft Glow: frame 1 (amount 0) is bit-identical to `Src`; on frame 2 light
spreads past the square, and the light added per channel follows the tint
(G/R = 0.5, B/R = 0.25). Two HD frames rendered in 0.85 s, sidecar start
included. To make a test image, build it in BATIQ as above rather than
encoding one by hand.

## 4. Submit it

```json
{"jsonrpc":"2.0","id":2,"method":"changes.submit","params":{"path":"/abs/path/soft-glow","name":"Soft Glow node","summary":"Adds a node that gives bright areas a tinted glow.","author":"Claude"}}
```

`path` is your extension's folder (or a folder of several). BATIQ copies
it: editing your folder afterwards changes nothing, so to change the node,
bump its `version` and submit again. The reply is the change set,
`"state": "pending"` (`"state_label": "Waiting for you"`). A running BATIQ
shows it at once: a notice with **Accept**, **Review** and **Reject**, and a
badge in the top bar until it is decided. Tell the user, in one line, what
it adds and that it waits for them there (also in **Settings > Extensions >
Agent changes**). Do not call `changes.accept` yourself unless the user asks
you to.

## 5. What the user can always do

- **Roll back** any change set, or all of them, in Settings > Extensions;
  whatever it replaced comes back.
- **Safe mode:** hold Shift while BATIQ starts (macOS, Windows), start it
  with `--safe-mode`, or set `BATIQ_SAFE_MODE=1`: stock BATIQ, no
  extensions.
- If BATIQ crashes while starting after a change, the next start rolls that change
  back by itself.
- Projects that use a node whose extension is gone keep its settings and
  render again once it is back.

## 6. Rules

- One change set per request; give it a name a person understands.
- To change a node you made, bump `version` and submit again; accepting it
  replaces the older one, and rolling it back brings the older one back.
- Never overwrite the user's project to show off a node: write a new
  `destination`. Note that `new: true` with a `destination` that already
  exists replaces that file. Whenever a project is overwritten,
  `batiq-headless` first keeps the previous file in BATIQ's data folder and
  names it as `previous_version` in the reply; tell the user if you did.
- Ask before you add an extension that needs the network, a download or a
  separate install: say what and why.
