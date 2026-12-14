# Snipshot

<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Snipshot" />
</p>

<p align="center">
  <strong>Capture · Frame · Annotate · Export</strong><br/>
  A fast desktop screenshot studio for Windows.
</p>

<p align="center">
  <img src="assets/preview.png" alt="Snipshot Capture preview" width="800" />
</p>

---

**Snipshot** turns raw screenshots into polished, share-ready visuals. Capture any screen, region, or window, frame the shot in an editorial mockup, annotate it, and export locally — without leaving your desktop.

This repository hosts **Windows release binaries and auto-updates**. The source lives in [fabwaseem/snipshot-v2](https://github.com/fabwaseem/snipshot-v2); the website is [snipshot-alpha.vercel.app](https://snipshot-alpha.vercel.app).

## Download

Grab the latest installer from the [Releases](https://github.com/fabwaseem/snipshot-releases/releases) page.

| Platform | Artifact |
|----------|----------|
| Windows | NSIS installer (`.exe`) |

The app checks for signed updates automatically after launch (Settings → Updates → Check).

## Features

### Capture

- **Fullscreen** — pick any monitor and capture the whole display
- **Region** — drag a rectangle on any screen
- **Window** — hover-highlight and click a window to capture it
- **Multi-monitor** — overlays work across every connected display
- **Import** — open an image (`Ctrl+O`), paste from the clipboard, or drag & drop onto the editor
- **System tray** — stay in the background and capture anytime
- **Global hotkeys** (configurable) — defaults: `Ctrl+Shift+1` fullscreen · `Ctrl+Shift+2` region · `Ctrl+Shift+3` window

### Mockup & framing

- **Mockup styles** — Default, Glass, Inset, Border, Retro, and Stack, each with fine-tuned controls
- **Padding & corners** — Sharp / Curved / Round presets plus precise radius sliders
- **Shadows** — opacity, blur, spread, offset, and a directional light pad
- **Hide mockup** — strip chrome when you only need the framed canvas
- **Backgrounds** — transparent, solid colors, gradients, or catalog images
- **From image** — pull solids, gradients, and mesh looks from your shot’s palette
- **Frame sizes** — custom dimensions or ratios (16:9, 1:1, 9:16, and more)
- **Platform presets** — Instagram, Twitter/X, YouTube, Pinterest, Dribbble, and App Store sizes
- **Scenes** — shadow overlays or decorative shape packs with drag, lock, and randomize
- **Effects** — background noise & blur, plus watermark layouts, styles, and positioning

### Annotate

- **Tools** — select, rectangle, ellipse, arrow, line, text, and spotlight
- **Styling** — stroke colors, width, opacity, fill, corner radius, font size / bold / italic
- **History** — undo / redo with deep edit history

### Export

- **Formats** — PNG, JPEG, and WebP
- **Scale** — 1× (FHD), 2× (4K), or 3× (6K)
- **Quick save** — export to a folder (`Ctrl+S`) with timestamp, date, or increment filenames
- **Clipboard** — copy as PNG (`Ctrl+C`); optional auto-copy on capture
- **Quality** — JPEG / WebP quality controls in export settings

### Polish

- **Surprise** — one-click palette-matched looks (background, style, shadow, scene, and more)
- **Preview mode** — chrome-free canvas for a clean final check
- **Start over** — reset the editor and return to capture when you’re done

## Privacy

Snipshot processes screenshots on your machine. Captures are **not uploaded** by the app.

Optional catalog background images may load from the network when you choose that background type. Auto-update checks GitHub Releases for newer builds.

## Requirements

- Windows 10 or later
- A display (multi-monitor supported)

## License

[MIT](https://github.com/fabwaseem/snipshot-v2/blob/main/LICENSE). Built by [Waseem Anjum](https://fabwaseem.com).
