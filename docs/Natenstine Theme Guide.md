# Natenstine Theme Guide

Learn one card at a time. Open the [practice note](Natenstine%20Practice%20Note.md) to try the examples without touching your own notes. The screenshots use sample notes in desktop Obsidian 1.14.4. Open a PNG in the `images` folder to read it at full size. On a phone, tap where a card says click. Use **⋯** for note actions and touch and hold for a context menu.

[[#01 Install and select Natenstine|Start here]] · [[#05 Make a Markdown table|Tables and databases]] · [[#09 Mark evidence, sources, and open questions|Research layouts]] · [[#17 Read a source PDF|Print and PDF]] · [[#19 Make a small cosmetic change|Cosmetic changes]]

## 01 Install and select Natenstine

1. In Obsidian, open **Settings → Appearance → Themes**. Click the folder icon to open the vault’s themes folder.
2. Create a **Natenstine** folder there. Put `theme.css` and `manifest.json` inside it. If you have the theme ZIP, extract the **Natenstine** folder from it.
3. Back in **Settings → Appearance**, select **Natenstine** in the **Themes** dropdown. Reopen Obsidian if the theme hasn’t appeared yet.

![Appearance settings showing Natenstine selected, the base colour scheme, and the Accent color control](images/01-appearance.png)

## 02 Choose a palette and learn the shortcuts

In **Settings → Appearance → Base color scheme**, choose **Light**, **Dark**, or **Adapt to system**. Light uses oxblood on cream. Dark uses green on charcoal. Cinzel Decorative is used for titles, Cinzel for headings, and Inter for prose and controls.

Choose **Accent color** to try another accent. A saved accent carries across themes in that vault. Use the reset icon beside **Accent color** to return to Natenstine’s defaults. In some languages these settings are called **Accent colour** and **Base colour scheme**.

![Light mode with oxblood accents, cream paper, a rounded Properties panel, and task markers](images/02-light.png)

![The same notes in dark mode with green accents and charcoal surfaces](images/02-dark.png)

| Action | Windows and Linux | Mac |
| --- | --- | --- |
| Find and open a note | `Ctrl+O` | `Cmd+O` |
| Find a command | `Ctrl+P` | `Cmd+P` |
| Switch between Reading and Editing view | `Ctrl+E` | `Cmd+E` |
| Add a property to the current note | `Ctrl+;` | `Cmd+;` |
| Find text in the current note or PDF | `Ctrl+F` | `Cmd+F` |
| Search the vault | `Ctrl+Shift+F` | `Cmd+Shift+F` |
| Open Graph view | Ctrl+G | Cmd+G |
| Adjust note text size | `Ctrl+Scroll` | `Cmd+Scroll` |
| Move keyboard focus | `Tab` / `Shift+Tab` | `Tab` / `Shift+Tab` |

These are desktop shortcuts. See **Settings → Hotkeys** for your assignments. For the scroll shortcut, enable **Quick font size adjustment** in **Settings → Appearance**. To edit raw Markdown, enter Editing view and choose **⋯ → Source mode**, or run **Toggle Live Preview/Source mode** from the command palette. Live Preview renders the note while you type. Reading view shows the finished result.

## 03 Set your reading preferences

1. Open **Settings → Community plugins**. Enable community plugins if needed, then choose **Browse → Style Settings → Install → Enable**.
2. Open **Settings → Style Settings → Natenstine**. The base theme works as soon as you select it. Style Settings gives you the controls below.
3. For width presets, also enable **Settings → Editor → Readable line length**. Set the base note text size under **Settings → Appearance → Font size**.

| Control | What to try |
| --- | --- |
| **Reading width** | Narrow `64ch`, Standard `76ch`, or Wide `90ch`. Start with Standard for prose. |
| **Note line spacing** | Compact `1.5`, Standard `1.65`, or Relaxed `1.8`. Try Relaxed for long reading sessions. |
| **Quieter titles** | Switch titles and level-one headings from Cinzel Decorative to Cinzel. |
| **Plain initials** | Match title initials to the surrounding text colour. |
| **Stronger contrast** | Strengthen secondary text, dividers, selection, and focus outlines. |
| **Follow system contrast** | Apply the stronger treatment when your system reports a higher contrast preference. |
| **Desktop writing focus** | Highlight the active editing line and soften inactive pane headers. See card 16. |

![Natenstine’s Style Settings panel with its reading, title, contrast, and focus controls](images/03-style-settings.png)

![Stronger contrast applied to Properties, with firmer dividers and darker secondary labels](images/03-contrast-result.png)

## 04 Set a layout on one note

Click **Add property** at the top of the note, or use the shortcut on card 02. Choose `cssclasses` and add one class per value. If the panel is hidden, set **Settings → Editor → Properties in document → Visible**. In Source mode you can paste this at the very top, or add the values to the note’s existing Properties block.

```yaml
---
cssclasses:
  - natenstine-wide-tables
  - natenstine-wide-bases
---
```

| Class | Result |
| --- | --- |
| `natenstine-wide` | The whole note uses the available pane width. |
| `natenstine-quiet` | The note gets quieter Cinzel titles, plain initials, and subtler quote and table styling. |
| `natenstine-wide-tables` | Top-level Markdown tables widen while paragraphs keep their usual width. |
| `natenstine-wide-bases` | Top-level Bases embeds and inline `base` blocks widen while paragraphs keep their usual width. |
| `natenstine-code-scroll` | Long fenced code lines stay intact and scroll sideways in Reading view. |

Width classes work with **Readable line length** enabled. Combine them as needed. Nested blocks follow their parent’s width. Remove a value from `cssclasses` to return that feature to its default.

![A note with cssclasses in Properties, standard-width prose, and a wide Markdown table](images/04-layouts.png)

![A note using the wide and quiet classes together, with Cinzel and a plain title initial](images/04-quiet-wide.png)

## 05 Make a Markdown table

In Editing view, open the command palette and run **Insert table**. In Live Preview, click a cell to edit it. Right-click a cell for row and column actions. You can also paste this in Source mode.

```markdown
| Survey | Year | Finding |
| --- | ---: | --- |
| First plate | 1848 | Ford marked |
| Second plate | 1856 | South bridge |
```

The colon at the right of `---:` aligns that column to the right. In a narrow pane, scroll the table sideways. Use `natenstine-wide-tables` when the table needs more space than the prose.

![An editable table in Live Preview with the native row and column controls](images/05-table-editor.png)

## 06 Build a Base and switch views

1. Enable **Bases** under **Settings → Core plugins**. Add a shared note property such as `status` to a few notes.
2. Run **Bases: Create new base**. Use **Properties** to choose the columns. Use **Filter**, **Sort**, or **Group** to narrow or organise the records.
3. Open the current view name and choose **Add view → Cards** to make a card view. Select the view name again to switch between Table and Cards.
4. To place an existing Base in a note, type `![[Research Catalog.base]]`, using your own Base filename. **Bases: Insert new base** creates a new Base and inserts it at the cursor. Add `natenstine-wide-bases` to give a top-level embed more space.

For a Base contained entirely in the note, paste this in Source mode. It shows up to five Markdown notes with their status. Use Reading view to see the result.

````markdown
```base
filters:
  and:
    - 'file.ext == "md"'
views:
  - type: table
    name: Research notes
    limit: 5
    order:
      - file.name
      - note.status
```
````

![A Bases table with properties, a header row, and the Sort, Filter, Group, and Properties controls](images/06-bases-table.png)

![A Bases Cards view showing each note title and two properties on a rounded card](images/06-bases-cards.png)

## 07 Organise a Canvas

Enable **Canvas** under **Settings → Core plugins**, then run **Canvas: Create new canvas**. Drag a note from Files to the board, or use the bottom toolbar to add a text card. Drag between card edges to connect them. Select related cards and use the right-click menu to group them. Use the colour control on a selected card or group to assign a colour.

Natenstine softens the grid and gives labels more contrast. Colours you assign to Canvas items stay with those items.

![Canvas with labelled groups, connected cards, and an explicitly coloured group on the themed grid](images/07-canvas.png)

## 08 Link, embed, and cite

Type `[[` in Editing view and pick a note from the suggestions. Confirm in Reading view. Resolved links are underlined, and unresolved links use a dashed underline. An embed shows content in the note and provides a source link.

```markdown
[[Archive Reference]]
[[Archive Reference#Survey of 1848|See the original survey]]
![[Archive Reference#Survey of 1848]]

The ford appears on the first plate.[^survey]

[^survey]: See [[Archive Reference#Survey of 1848]], plate four.
```

Use `![[Archive Reference]]` for the whole note, or `![[Archive Reference#^alder-line]]` for a block with that ID. Choose the actual heading or block when Obsidian offers suggestions. Click the footnote number to read the citation and the return arrow to go back.

![Reading view showing a resolved link, a dashed unresolved link, an embedded source, and an underlined footnote](images/08-references.png)

## 09 Mark evidence, sources, and open questions

Run **Insert callout** from the command palette, or paste a block below into Editing view. Every line of the callout starts with `>`.

```markdown
> [!evidence] Map comparison
> Two surviving maps place the bridge at the bend.

> [!source] Survey of 1848
> [[Archive Reference]], plate four.

> [!open-question]- Which map came first?
> Check the date on the reverse.
```

Put `-` after the type to start folded, or `+` to start expanded and foldable. Click the callout heading to open or fold it. The open-question panel has a dashed edge.

![Evidence, Source, and Open question callouts with different icons and a folded question](images/09-callouts.png)

## 10 Caption a picture or build a gallery

Attach or drag an image into the vault first, then replace the example filename with yours. Use `[!figure]` for one image or `[!gallery]` for a set. Use an italic paragraph for a caption and the text after `|` as the image description.

```markdown
> [!figure] Survey plate
> ![[Survey plate.png|Western reach survey]]
>
> *Figure 1. Western reach, 1848.*
>
> [[Archive Reference|Source notes]]

> [!gallery] Survey plates
> - ![[Survey plate.png|Western reach survey]]
>
>   *Figure 1. Western reach.*
>
> - ![[Second plate.png|North crossing survey]]
>
>   *Figure 2. North crossing.*
```

Keep gallery captions indented under their own list item. Gallery columns adapt to the pane and stack in narrow layouts and PDF export.

![A single figure with a visible caption and source link](images/10-figure.png)

![Two captioned figures in a side-by-side gallery](images/10-gallery.png)

## 11 Add a dossier beside the prose

Put the callout before the paragraph it should sit beside. Use Reading view in a wide pane for the side-by-side layout. It stacks in the editor and in narrow panes and on phones.

```markdown
> [!dossier] Western Reach
> ![[Survey plate.png|Map of the western reach]]
>
> - **Location:** North crossing
> - **Source:** [[Archive Reference]]

The alder bank marks the first bend on the survey route.
```

![A wide Reading view with dossier facts and an image beside the note’s prose](images/11-dossier.png)

![The same dossier in a narrow pane, stacked above the prose](images/11-dossier-stacked.png)

## 12 Write a timeline

Create a Markdown list inside `[!timeline]`. Put entries in the order you want them read. Bold the date to give it the theme’s date styling.

```markdown
> [!timeline] Field surveys
> - **14 March 1848** — First survey records the ford.
> - **3 May 1856** — Notebook records the south bridge.
```

![A timeline callout with bold dates, ordered entries, and a vertical guide line](images/12-timeline.png)

## 13 Track task states

Paste into a note in Editing view. Read the symbols in Reading view or Live Preview.

| Type | Result |
| --- | --- |
| `- [ ] Read the map` | Open checkbox |
| `- [/] Compare maps` | In progress, slash |
| `- [>] Revisit in spring` | Deferred, chevron |
| `- [-] Use the damaged plate` | Cancelled, cross |
| `- [x] Transcribe the ledger` | Completed checkmark and strikethrough |

![Five task states in a note, including open, in progress, deferred, cancelled, and completed](images/13-tasks.png)

The markers also appear in **Tasks** and **Dataview** query results. Install the relevant plugin from **Settings → Community plugins** if you use queries. In **Settings → Tasks → Task statuses**, add `>` as a custom status if you want Tasks to include it in status filters or checkbox cycling. Use the plugin settings to choose what follows that status.

````markdown
```tasks
path includes Status Register
```

```dataview
TASK
FROM "Status Register"
```
````

Replace `Status Register` with a note containing tasks. The theme supplies the markers. The plugins handle queries and changes to tasks.

![Tasks and Dataview queries showing the same alternate checkbox markers](images/13-task-queries.png)

## 14 Keep long code readable

Use single backticks for inline code and triple backticks for a fenced block. You can add a language after the opening fence. In Reading view, hover over the block to find **Copy**, or press `Tab` until the button gets focus and use `Enter` or `Space`. On a phone, tap **Copy**.

````markdown
```text
Record ID          Source
WEST-1848-0001     Survey plate four
```
````

Add `natenstine-code-scroll` to the note’s `cssclasses` when you need to preserve columns or long lines. Scroll within the block to see the rest.

![A fenced code block with the keyboard focus ring visible on the Copy button](images/14-code.png)

## 15 Navigate a research vault

Enable the relevant core plugins under **Settings → Core plugins**. Open the note, then use the command palette.

| To do this | Run this command |
| --- | --- |
| Jump through headings | **Outline: Show outline**, then click a heading |
| See notes that link here | **Backlinks: Show backlinks** |
| Follow links out of this note | **Outgoing links: Show outgoing links** |
| Keep this note handy | **Bookmarks: Bookmark…**, then **Bookmarks: Show bookmarks** |
| See related notes visually | **Graph view: Open local graph**, or use card 02’s shortcut for the whole vault |

For backlinks below the note, choose **⋯ → Backlinks in document**. Use **⋯ → Open linked view** if you want the Outline, Backlinks, or Local graph next to a note. Natenstine marks active Outline and Bookmark rows, separates backlink previews from the background, and uses its palette for Graph lines and node highlights.

![An active Outline heading and a Backlinks panel showing a source note](images/15-navigation.png)

![Graph view with the active palette, note nodes, and visible connecting lines](images/15-graph.png)

## 16 Focus while writing

In **Settings → Style Settings → Natenstine**, enable **Desktop writing focus**. Open a note in Editing view and place the cursor in a paragraph. The active line gets a tint. To see an inactive pane beside it, use **⋯ → Split right**, then return to the pane you’re editing.

![Editing view in a split workspace with a tinted active line and a softer inactive pane header](images/16-writing-focus.png)

## 17 Read a source PDF

Open a PDF from Files or the Quick switcher. Use **Toggle sidebar** in the PDF toolbar to show the thumbnails, then click a page. Use the **zoom** controls for detail and `Ctrl+F` or `Cmd+F` to search. Use the arrows to move between matches.

Natenstine styles the toolbar, thumbnails, and search surface. The **Display options** menu controls how Obsidian displays the PDF pages themselves.

![A PDF viewer with the thumbnail sidebar, the search field, and a source page visible](images/17-pdf-viewer.png)

## 18 Export a note and place page breaks

1. Open the note. Choose **⋯ → Export to PDF…**, or run **Export to PDF…** from the command palette.
2. Choose the page size, orientation, and other options in the dialog. Click **Export to PDF**, then choose the save location.
3. For a deliberate break, place this on its own between two sections, with a blank line above and below.

```markdown
> [!page-break] Page break
```

The marker shows while you work and disappears from the PDF. The following section starts on the next page. Either app palette exports white pages with dark type and oxblood accents. Check the exported pages once if you are printing a long table, gallery, or report.

![Obsidian’s native Export to PDF dialog with paper size and export controls](images/18-export-dialog.png)

![The exported PDF showing three separate sections in three thumbnail pages](images/18-page-break.png)

## 19 Make a small cosmetic change

For a vault-wide change, open **Settings → Appearance**. Use **Accent color** for accents. Use **Manage** next to **Interface font**, **Text font**, or **Monospace font** to choose a font. For reading width, spacing, and title style, use **Style Settings → Natenstine**. For a change on one note, use a class from card 04. If you want finer control, try a CSS snippet.

1. Open **Settings → Appearance → CSS snippets**. Click the folder icon.
2. Create a plain text file called `natenstine-extra-spacing.css` and put the code below inside it.
3. Reload the snippets list and enable **natenstine-extra-spacing**. Add `guide-comfort` to the `cssclasses` of one note and open it.

```css
.markdown-preview-view.guide-comfort,
.markdown-source-view.guide-comfort {
  --natenstine-line-spacing: 1.8;
}
```

Remove the class to return that note to the theme’s spacing, or disable the snippet in **Appearance**. Use the same approach for another local style you want to try on a scratch note.

![A scratch note with the guide-comfort class enabled and visibly relaxed line spacing](images/19-cosmetic.png)

## Quick checks

| If you see this | Check here |
| --- | --- |
| The theme looks right but uses a different accent | **Settings → Appearance → Accent color** and the reset icon |
| The reading controls are missing | **Community plugins → Style Settings** is installed and enabled |
| A width preset or class seems inactive | **Editor → Readable line length**, then check the class spelling |
| You can see the raw callout, table, or embed text | Switch to Reading view or Live Preview |
| The Base or Canvas commands are missing | Enable **Bases** or **Canvas** under **Core plugins** |
| A gallery caption is outside its card | Keep the blank quoted line and indent the caption under its bullet |

Further help is available in Obsidian’s guides for [settings](https://obsidian.md/help/settings), [hotkeys](https://obsidian.md/help/hotkeys), [Markdown views](https://obsidian.md/help/edit-and-read), [Properties](https://obsidian.md/help/properties), [callouts](https://obsidian.md/help/callouts), [Bases](https://obsidian.md/help/bases/create-base), [Bases syntax](https://obsidian.md/help/bases/syntax), and [Canvas](https://obsidian.md/help/plugins/canvas).
