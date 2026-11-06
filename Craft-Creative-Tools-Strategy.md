# Craft Creative Tools Strategy

## What "Craft Tools" Means for SigmaOS

Craft tools cover: **3D, Animation, Art, CAD, Design, Effects, Figures, Film, Fonts, Grid, Lighting, PDF, Photo, Print, Sound, Vector, Voice, and Word**. SigmaOS's creative strategy follows the core engineering principle: **make mature open-source creative software install and run reliably before building new bespoke applications**.

> [!IMPORTANT]
> SigmaOS Craft components are modular scaffolds designed for integration. GPU drivers (DRM/KMS), audio interfaces (PipeWire/ALSA), and hardware peripherals (tablets, color-calibrated displays) must reach verified runtime status before creative workflows can be considered production-ready.

---

## Gap Analysis: SigmaOS vs Mature Creative Platforms

| Area | SigmaOS today | Mature creative tools (Blender, Krita, Inkscape, Kdenlive) |
|---|---|---|
| **Applications** | Craft components are modular scaffolds; integration pending | Mature tools exist for 3D, CAD, illustration, photo, video, audio |
| **GPU support** | Basic framebuffer/virtio; DRM/KMS and hardware acceleration in progress | Full GPU acceleration via Vulkan, OpenGL, OpenCL, OptiX, CUDA |
| **Hardware** | Tablet input, color calibration, MIDI interfaces not yet validated | Full integration with Wacom/libinput, PipeWire low-latency, ICC color |
| **File formats** | AST/data models implemented; full round-trip tests required | Native support for .blend, .kra, .svg, glTF, OpenEXR, WAV, FLAC |
| **Creative workflows** | Core registries defined; asset management & plugins pending | Complete pipelines, node-based shaders, non-destructive editing |
| **Performance** | Basic unit-tested scaffolds | Heavy multi-threaded SIMD, GPU compute, low-latency audio buffering |
| **Accessibility** | Basic keyboard navigation scaffold | Standard accessibility hooks, high-contrast, zoom, custom keymaps |
| **Packaging** | Initial component definitions | Established Flatpak, AppImage, and native distro package trees |
| **Interoperability** | Common data structs in `SigmaOS-craft-libs` | Standard pipelines: SVG, PDF, glTF, USD, OpenColorIO, OpenTimelineIO |
| **Support** | Architecture specifications centralized in wiki | Extensive user communities, tutorials, sample projects, bug trackers |

---

## 10 Key Gaps to Address

1. **Platform capability first**: Complete graphics drivers, GPU acceleration, input device handling (pen pressure, tilt), audio latency, fonts, and color management.
2. **Package upstream applications first**: Prioritize Blender (3D), Krita/GIMP (art/photo), Inkscape (vector), FreeCAD (CAD), Kdenlive/Shotcut (video), and Ardour (sound).
3. **Define a small creative profile**: Offer a selectable package profile (`SigmaOS-creative-profile`) rather than requiring manual multi-app installation.
4. **Validate real project formats**: Test opening, editing, saving, and exporting representative projects; document format and feature limitations.
5. **Support professional peripherals**: Prioritize GPU compute, pen tablets, color-calibrated displays, cameras, MIDI controllers, and low-latency audio interfaces.
6. **Provide predictable asset handling**: Integrate fonts, color profiles, codecs, plugins, presets, and project directories with file management and backups.
7. **Secure untrusted content**: Sandbox plugins and imported assets; verify downloaded recipes and packages; isolate network access.
8. **Build reproducible performance tests**: Measure render time, video export fps, audio buffer latency (xruns), and memory usage under load.
9. **Write user workflows**: Document installation, GPU setup, codec configuration, tablet calibration, color profiles, and project backup routines.
10. **Track upstream updates**: Publish package recipes, supported hardware matrices, known issues, licenses, and security errata.

---

## Craft Sub-Repository Layout

| Repository | Upstream Reference | Purpose | Status |
|---|---|---|---|
| [SigmaOS-craft-3d](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-3d) | Blender | 3D modelling, scene management, glTF export | Scaffold |
| [SigmaOS-craft-animation](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-animation) | Blender, Synfig | Keyframes, timelines, rigging, render pipeline | Scaffold |
| [SigmaOS-craft-art](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-art) | Krita, GIMP | Digital painting, brush engine, layer management | Scaffold |
| [SigmaOS-craft-cad](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-cad) | FreeCAD, OpenSCAD | Parametric modelling, constraint solving, STEP/DXF | Scaffold |
| [SigmaOS-craft-libs](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-libs) | — | Shared color, fonts, codecs, ICC profile abstractions | Scaffold |
| [SigmaOS-craft-deck](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-deck) | Hype, Reveal.js | Presentation and deck design | Scaffold |
| [SigmaOS-craft-design](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-design) | Penpot | UI/UX design tokens, component library | Scaffold |
| [SigmaOS-craft-effect](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-effect) | Natron | Visual effects, compositing chain, filters | Scaffold |
| [SigmaOS-craft-fig](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-fig) | Inkscape | Vector illustration, SVG model, path operations | Scaffold |
| [SigmaOS-craft-film](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-film) | Kdenlive, Shotcut | Video editing, timeline, clip management | Scaffold |
| [SigmaOS-craft-font](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-font) | fontconfig, FreeType | Font catalog, loading, variable font support | Scaffold |
| [SigmaOS-craft-grid](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-grid) | — | Column grids, baseline grids, layout guides | Scaffold |
| [SigmaOS-craft-light](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-light) | ACES, OCIO | Lighting, HDR, exposure, tone mapping | Scaffold |
| [SigmaOS-craft-pdf](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-pdf) | Scribus | Vector-accurate PDF, pre-press, CMYK separations | Scaffold |
| [SigmaOS-craft-photo](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-photo) | Darktable, RawTherapee | RAW processing, color grading, non-destructive edits | Scaffold |
| [SigmaOS-craft-print](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-print) | CUPS | Print and prepress, pagination, printer drivers | Scaffold |
| [SigmaOS-craft-sound](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-sound) | Ardour, Audacity | DAW session, tracks, effects, low-latency audio | Scaffold |
| [SigmaOS-craft-vector](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-vector) | Inkscape | SVG rendering, path boolean ops, Inkscape compat | Scaffold |
| [SigmaOS-craft-voice](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-voice) | Whisper, Audacity | Voice recording, transcription, audio notes | Scaffold |
| [SigmaOS-craft-word](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-word) | AbiWord | Word processing, rich text, templates | Scaffold |
| [SigmaOS-creative-profile](https://github.com/AaryanSinghChauhan09/SigmaOS-creative-profile) | Flathub profiles | Curated package selections (Blender, Krita, Inkscape) | Scaffold |
| [SigmaOS-creative-packaging](https://github.com/AaryanSinghChauhan09/SigmaOS-creative-packaging) | — | Upstream recipes, licenses, signatures, update metadata | Scaffold |
| [SigmaOS-creative-tests](https://github.com/AaryanSinghChauhan09/SigmaOS-creative-tests) | — | Format, GPU, performance, accessibility, peripheral tests | Scaffold |
| [SigmaOS-creative-guide](https://github.com/AaryanSinghChauhan09/SigmaOS-creative-guide) | Linux Mint User Guide | Workflows for installation, GPU, codecs, tablets, backup | Scaffold |
| [SigmaOS-media-stack](https://github.com/AaryanSinghChauhan09/SigmaOS-media-stack) | Mesa, PipeWire | Graphics, codecs, color management, audio, device integration | Scaffold |

---

## Architectural Principles Applied

- **Gall's Law**: Start simple — package one app that works (e.g. Krita via Flatpak) before adding twenty that fail.
- **Separation of Mechanism and Policy**: `SigmaOS-media-stack` provides hardware mechanisms (GPU, PipeWire, VA-API); `SigmaOS-creative-profile` decides what creative profiles to deploy.
- **Modularity & Reusability**: Shared creative data structures (Color, FontRef, ICC) live in `SigmaOS-craft-libs` to prevent code duplication.
- **Ninety-Ninety Rule**: Building basic scaffolds is the first 90%; hardware peripheral integration, low-latency buffering, and color calibration take the remaining 90%.
- **Talk Is Cheap, Show Me the Code**: Claims of hardware tablet or GPU support must link to reproducible test cases in `SigmaOS-creative-tests`.
