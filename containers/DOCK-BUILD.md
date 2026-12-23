# Dock build of skia-canvas 4.0.1 (v4.0.1-dock.4)

Built like upstream's Linux release, except that Skia is compiled from source so that the legacy
shader contexts skia-canvas 3.0.8 (Skia m140) drew bitmaps with are compiled in again.

1. Container `ghcr.io/samizdatco/skia-canvas-glibc:2026.09`.
2. rust-skia `0.153.3` next to this checkout (`../rust-skia`), with its `skia-bindings/skia` submodule.
3. Apply `containers/use-static-fontconfig.patch` (with `-F10`, as `build.yml` does),
   `containers/dock-skia-legacy-shadercontext.patch` (defines `SK_ENABLE_LEGACY_SHADERCONTEXT` in Skia's
   `include/config/SkUserConfig.h`) and `containers/dock-skia-glyph-subpixel.patch` with `patch -p1` in
   `../rust-skia`.
4. In this checkout: `make with-local-skia`, then `FORCE_SKIA_BUILD=1 make optimized`.

Dock changes on top of 4.0.1: font files under `SKIA_CANVAS_MMAP_FONTS` are memory-mapped (dock.1);
shadows use the `drop_shadow_only` image filter unless `SKIA_CANVAS_MASK_SHADOWS` is set (dock.2);
a canvas drawn as an image rasterizes with default surface props, as 3.0.8 did (dock.3);
`ctx.fontFineSubpixel = true` places glyph masks on 1/64 px of the pen instead of Skia's quarter pixel,
through an `SkFont` flag that gives those glyphs their own strikes, so a context that leaves it off draws
as before (dock.4, https://github.com/Dcard/Dock/issues/60655).
See https://github.com/Dcard/Dock/issues/48975
