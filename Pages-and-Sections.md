# Pages and sections

A section is a run of pages with the same setup. Most documents have one.

| Method of the document | What it returns |
|---|---|
| `Section()` | the last section |
| `Sections()` | all of them, in reading order |
| `AddSection(style...)` | a new one, starting on a new page |

| Method of `lauda.Section` | What it does |
|---|---|
| `SetPage(style)` | changes the pages |
| `Header(kind...)` | the header, created if needed |
| `Footer(kind...)` | the footer |

```go
page, err := doc.Section()
if err != nil {
	return err
}
page.SetPage(lauda.PageStyle{
	Size:    lauda.A4,
	Margins: &lauda.Margins{Top: lauda.Cm(2.5), Right: lauda.Cm(2), Bottom: lauda.Cm(2), Left: lauda.Cm(3)},
})

footer, err := page.Footer()
if err != nil {
	return err
}
footer.AddParagraph().AddText("Page ").AddPageNumber().AddText(" of ").AddPageCount()

if _, err := doc.AddSection(lauda.PageStyle{Orientation: lauda.Landscape}); err != nil {
	return err
}
```

A header or footer is a [`Container`](Writing-Content).

## Which pages show a header

| `lauda.PageKind` | Pages |
|---|---|
| `DefaultPages` | every page without a more specific one |
| `FirstPage` | the first page of the section |
| `EvenPages` | even pages; `DefaultPages` then means the odd ones |

A new section shows the headers and footers of the previous one until it gets its own.
See also [Differences between formats](Format-Differences).

## PageStyle

| Field | Meaning |
|---|---|
| `Size` | `lauda.A3`, `A4`, `A5`, `Letter`, `Legal`, or any `lauda.PaperSize{Width, Height}` |
| `Orientation` | `Portrait`, `Landscape`, or `OrientationDefault` |
| `Margins` | `*lauda.Margins{Top, Right, Bottom, Left}` |
| `HeaderDistance`, `FooterDistance` | from the edge of the sheet |
| `FirstNumber` | restarts page numbering |
| `NumberFormat` | `FormatDecimal`, `FormatLowerRoman`, `FormatUpperRoman`, `FormatLowerLetter`, `FormatUpperLetter` |
| `Columns`, `ColumnGap` | columns of text, up to 45 |
| `Borders` | lines around the text of each page |
| `VAlign` | places the text between the margins (`.docx` only) |
| `Continuous` | starts on the same page (`.docx` only) |

Zero fields are left as they are.

```go
if _, err := doc.AddSection(lauda.PageStyle{
	Columns:      2,
	NumberFormat: lauda.FormatLowerRoman,
	Borders:      lauda.AllBorders(lauda.Border{Color: "1565C0"}),
}); err != nil {
	return err
}
```
