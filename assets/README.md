# Assets

Visual assets for the GitHub profile README.

| File | Purpose |
|---|---|
| [`profile-banner.svg`](./profile-banner.svg) | Header banner shown at the top of the profile README |

## Profile banner

![Profile banner](./profile-banner.svg)

### Design specification

| Property | Value |
|---|---|
| Canvas | 1280 × 320 (4:1), `viewBox="0 0 1280 320"`, corner radius 14 |
| Background | Linear gradient `#0d1117` → `#0f1724` → `#112240`, with a 24 px dot grid at 14% opacity |
| Name | 46 px, weight 600, `#e6edf3` |
| Title | 24 px, weight 500, `#58a6ff` |
| Stack line | 18 px, `#8b949e`; separators in `#484f58` |
| Accent | `#58a6ff` (GitHub dark-theme blue), used for the title, the rule under it and the service graph |
| Typeface | System sans-serif stack: Segoe UI, -apple-system, Helvetica Neue, Arial |
| Motif | A static graph of connected service nodes around a central hub, with a dashed event-stream line beneath it |
| Motion | None |
| Accessibility | `role="img"` with `<title>` and `<desc>`; the README also sets `alt` text |

The palette follows GitHub's dark theme, so the banner sits naturally in dark mode and reads as a deliberate dark card in light mode.

### Editing

The SVG is hand-written and has no dependencies, so you can edit it in any text editor:

- **Name, title or stack line:** change the three `<text>` elements near the end of the file. Keep the name under about 30 characters at 46 px, or reduce `font-size`.
- **Accent colour:** replace `#58a6ff` throughout.
- **Graph:** nodes are the `<circle>` elements and edges are the `<line>` elements. The hub sits at (1000, 160).

Text renders with the viewer's system fonts, so letter widths vary slightly between Windows, macOS and Linux. The layout leaves about 80 px of slack on the right of the name for this.

### Exporting a PNG

Some places (LinkedIn, slides, social previews) need a raster image:

```bash
# Inkscape 1.x
inkscape profile-banner.svg --export-type=png --export-width=2560 --export-filename=profile-banner@2x.png
```

LinkedIn's background image is 1584 × 396 (also 4:1), so the same artwork scales to fit without cropping.

## External images used by the profile README

The README also loads images from third-party services. All of them were checked on 25 December 2026 and returned valid SVGs.

| Section | Service | Notes |
|---|---|---|
| Technology stack | [skillicons.dev](https://skillicons.dev) | `opensearch` has no icon there, so OpenSearch appears as text only |
| GitHub statistics | [github-profile-summary-cards](https://github.com/vn7n24fzkq/github-profile-summary-cards) | `stats` and `most-commit-language` cards. The `profile-details` card was left out because it displays an email address |
| Contribution graph | [ghchart](https://ghchart.rshah.org) | Static SVG of the public contribution calendar |

The widely used `github-readme-stats.vercel.app` (HTTP 503) and `github-readme-activity-graph.vercel.app` (HTTP 402) public instances were failing on the check date. They are deliberately not used.

Free third-party services can go offline. If a card breaks, either remove that block or generate the stats yourself with a scheduled GitHub Action (for example, [lowlighter/metrics](https://github.com/lowlighter/metrics)) that commits an SVG into this folder.
