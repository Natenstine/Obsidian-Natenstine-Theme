---
cssclasses:
  - natenstine-wide-tables
  - natenstine-wide-bases
status: Draft
---

# Western Reach field notes

Open this note in Reading view to see the result, then switch to Editing view to inspect the Markdown. The figures use the guide’s own images so you can try them as soon as you add the guide folder to a vault.

> [!dossier] Western Reach
> ![](images/02-light.png)
>
> - **Location:** North crossing
> - **Status:** Draft

The alder bank marks the first bend in the survey route. Compare the dates below before drawing a conclusion.[^survey]

## Survey table

| Survey | Year | Finding |
| --- | ---: | --- |
| First plate | 1848 | Ford marked |
| Second plate | 1856 | South bridge |

> [!timeline] Field surveys
> - **14 March 1848** — The first survey records the ford.
> - **3 May 1856** — The notebook records the south bridge.

> [!evidence] Map comparison
> Both surveys place the crossing near the alder stand.

> [!source] Survey catalogue
> See the [[#Survey table|survey table]].

> [!open-question]- Which route was in use first?
> Check the date on the reverse of the plate.

## Inline Base

This Base displays the current practice note. Edit the `status` property at the top of this note and watch the table update.

```base
filters:
  and:
    - 'file.name == "Natenstine Practice Note"'
views:
  - type: table
    name: Practice status
    order:
      - file.name
      - note.status
```

## Follow-up

- [ ] Read the full survey
- [/] Compare the two maps
- [>] Revisit in spring
- [-] Use the damaged plate
- [x] Transcribe the ledger

> [!page-break] Page break

## Appendix

> [!figure] Sample plate
> ![Light mode sample](images/02-light.png)
>
> *Figure 1. Light mode sample.*

> [!gallery] Compare the two palettes
> - ![Light mode preview](images/02-light.png)
>
>   *Oxblood on cream.*
>
> - ![Dark mode preview](images/02-dark.png)
>
>   *Green on charcoal.*

[^survey]: Dates are examples for practising footnotes and layouts.
