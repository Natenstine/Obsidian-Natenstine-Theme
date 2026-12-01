# Natenstine

An Obsidian theme for long-form writing, research, and worldbuilding. Light mode pairs oxblood with warm cream. Dark mode pairs muted green with charcoal.

Cinzel Decorative is used for note titles and top-level headings, Cinzel for lower headings and callout titles, and Inter for prose and the interface. All three fonts are bundled for offline use.

[Light mode preview](screenshot.png) · [Dark mode preview](screenshot-dark.png)

[Illustrated Natenstine Theme Guide](docs/Natenstine%20Theme%20Guide.md)

## Install locally

Copy `manifest.json` and `theme.css` into `.obsidian/themes/Natenstine/` in your vault. In Obsidian, open **Settings → Appearance → Themes** and select **Natenstine**. Use Obsidian's **Base color scheme** to choose light, dark, or system mode.

Oxblood and green are Natenstine’s default accents. A custom accent chosen in **Settings → Appearance → Accent color** carries across themes in the vault. Use the reset icon to return to Natenstine’s defaults.

## Reading options

Install [Style Settings](https://community.obsidian.md/plugins/obsidian-style-settings) to find these options under **Settings → Style Settings → Natenstine**. The theme uses the standard values by default.

| Setting | Options |
| --- | --- |
| Reading width | Narrow (64ch), Standard (76ch), Wide (90ch). Applies when **Settings → Editor → Readable line length** is enabled. |
| Note line spacing | Compact (1.5), Standard (1.65), Relaxed (1.8). |
| Quieter titles | Use Cinzel for the inline note title and level-one headings. |
| Plain initials | Use the surrounding text colour for title and heading initials. |
| Stronger contrast | Strengthen secondary text, borders, selection, and focus outlines. |
| Follow system contrast | Apply the stronger contrast treatment when your system requests higher contrast. |
| Desktop writing focus | Tint the active editing line and soften inactive pane headers. |

Obsidian's **Font size** control still sets the note text size. File names and titles wrap in narrow panes, and wide Markdown tables scroll inside their own containers. Resolved links are underlined, missing wiki-links are dashed, and keyboard focus has a visible outline.

## Per-note layouts

Add layouts to the note's `cssclasses` property. Layouts can be combined.

```yaml
---
cssclasses:
  - natenstine-wide-tables
  - natenstine-wide-bases
---
```

- **`natenstine-wide`** uses the available pane width with the usual editor gutters. It suits wide Markdown tables and embedded Bases.
- **`natenstine-quiet`** uses Cinzel for titles, plain initials, and subtler blockquotes and table headings.
- **`natenstine-wide-tables`** gives top-level Markdown tables more room in Reading view and Live Preview while prose keeps its usual width.
- **`natenstine-wide-bases`** does the same for top-level embedded Bases, including inline `base` code blocks. Both block widths use Obsidian’s **Readable line length** setting. Nested blocks follow their parent’s width.
- **`natenstine-code-scroll`** preserves long lines and column alignment in fenced code blocks in Reading view. Scroll horizontally within the block to read the full line.

The code copy button can be reached by keyboard and appears when focused.

## Research views

Note Properties sit in a rounded panel with visible row dividers and focus states. Bases table headers, selection, and cards follow the current palette. Canvas uses a softer grid, more legible card and group labels, and preserves the colours assigned to individual items.

Embedded notes, headings, and blocks use a bordered panel with a visible source link. For example, `![[Archive Reference#Survey of 1848]]` embeds just that section.

Use `[!evidence]`, `[!source]`, and `[!open-question]` for research callouts. Each has its own icon, and open questions have a dashed edge.

```markdown
> [!evidence] Map comparison
> Two surviving maps place the bridge at the bend.
```

Use a `[!figure]` callout for a map or scan, with the caption on a separate italicised line. Footnote links and their return links are underlined.

```markdown
> [!figure] Survey plate
> ![[Survey plate.png]]
>
> *Figure 1. Western reach, survey of 1848.*
>
> [[Archive Reference#Survey of 1848|Source notes]]
```

Use a `[!gallery]` callout to group maps, scans, or reference images. Add each image as a list item with an optional caption indented beneath it. Columns adapt to the available note width.

```markdown
> [!gallery] Survey plates
> - ![[Survey plate.png|Western reach map]]
>
>   *Figure 1. The western reach.*
>
> - ![[Archive map.png|North crossing map]]
>
>   *Figure 2. The north crossing.*
```

Outline and Bookmarks use the current accent for active rows. Backlink previews use a distinct surface, and Graph lines and focused nodes follow the theme palette.

Use `[!dossier]` before a paragraph to put an image and key facts beside the prose in wide Reading view panes. In the editor and on phones or narrow panes, it stacks with the prose. Use `[!timeline]` with a list of dated entries and bold the dates for easier scanning.

```markdown
> [!dossier] Western Reach
> ![[Survey plate.png|Map of the western reach]]
>
> - **Location:** North crossing
> - **Source:** [[Archive Reference]]

The alder bank marks the first bend in the survey route.

> [!timeline] Field surveys
> - **14 March 1848** — First survey records the ford.
> - **3 May 1856** — Notebook records the south bridge.
```

## Task statuses

| Write | Status | Marker |
| --- | --- | --- |
| `- [/] Compare maps` | In progress | Slash |
| `- [>] Revisit in spring` | Deferred | Chevron |
| `- [-] Use the damaged plate` | Cancelled | Cross |

The markers work in notes and in Tasks and Dataview task results. In Tasks, register `>` as a custom status if you want to use it in status filters or checkbox cycling. The theme styles the symbols and the plugin manages their behaviour.

## Print and PDF

Choose **More options → Export to PDF** on a note. Either screen mode produces white pages with dark text and oxblood accents. Markdown tables fit the page, long code lines wrap, and the stylesheet keeps headings, table rows, and short callouts together where the page has room.

Put `> [!page-break] Page break` on its own between two sections to start the following section on a new PDF page. The marker is visible in Obsidian and hidden in the export.

The built-in PDF viewer uses Natenstine’s palette for the toolbar, thumbnails, and search controls. PDF page colours follow Obsidian’s own viewer setting.

The embedded fonts are distributed under the SIL Open Font License 1.1. The font notices are included in [theme.css](theme.css).
