# Differences between formats

The code is the same; a few results are not, because the formats work differently.

| Subject | `.docx` | `.odt` |
|---|---|---|
| Header of a new section | shared with the previous one until it gets its own | copied: later changes do not follow |
| First and even pages | show only what you put in them | set both header and footer to be sure |
| `FirstNumber` in the first section | any time | after the section has a paragraph or table |
| Page numbers in a table of contents | empty until updated | shown by LibreOffice |
| Rejecting a change of formatting | supported, except of numbering and merged cells | `ErrUnsupported` |
| Content controls | `Controls`, `SetControl` | none |
| `PageStyle.Continuous`, and `VAlignMiddle` or `VAlignBottom` of pages | supported | `ErrUnsupported` |
| Page borders | measured from the text outwards | drawn inside the margins, taking space from the text |
| `TableStyle.Style` | supported | `ErrUnsupported` |
| `TextBottomToTop` in a cell | in the format | an extension of LibreOffice |
| `SetBlock` and block marks inside a list item | supported | `ErrUnsupported` |
| A table added beside a list item | goes between the items | `Save` returns `ErrUnsupported` |
| Strict variant of the format | creation not supported | not applicable |
| Rows or cells that are alike | each written | may be written once: one `Row` or `Cell` stands for all |
| A paragraph of more than 1,048,576 spaces | not applicable | `Text` and `Replace` return `ErrTooLarge` |

## Looking inside the package

These are for programs that need the files of the package themselves.

### `*docx.Document`

| Method | What it returns |
|---|---|
| `MainPart()` | name of the part with the body |
| `ContentType(part)` | declared type of a part |
| `Relationships(part)` | links of a part, as `[]docx.Relationship` (`ID`, `Type`, `Target`, `External`); `""` for the package |

```go
word, err := docx.Open("report.docx")
if err != nil {
	return err
}
kind, err := word.ContentType(word.MainPart())
links, err := word.Relationships(word.MainPart())
```

### `*odt.Document`

| Method | What it returns |
|---|---|
| `MediaType()` | declared type of the document: text or template |
| `Manifest()` | the declared files, as `[]odt.ManifestEntry` (`Path`, `MediaType`, `Encrypted`) |

```go
text, err := odt.Open("report.odt")
if err != nil {
	return err
}
files, err := text.Manifest()
fmt.Println(text.MediaType(), len(files))
```
