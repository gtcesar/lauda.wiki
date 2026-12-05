# Writing content

## Body

```go
doc, err := docx.New() // or odt.New(), or Open to add to a file
body, err := doc.Body()
```

New content goes at the end.

## Container

The body, a table cell, a header, a footer and the place of a `SetBlock` mark are all a
`lauda.Container`, so they accept the same content.

| Method | What it adds |
|---|---|
| `AddParagraph(style...)` | an empty paragraph |
| `AddText(text, style...)` | a paragraph with one run of text |
| `AddHeading(level, text)` | a title of level 1 to 9 |
| `AddImage(data, style...)` | a paragraph with a picture ([Images](Images)) |
| `AddList(style...)` | a bulleted or numbered list ([Lists and styles](Lists-and-Styles)) |
| `AddTable(style...)` | a table ([Tables](Tables)) |
| `AddTOC(style...)` | a table of contents ([Links, notes and contents](Links-Notes-and-Contents)) |
| `Blocks()` | lists what is there ([Reading and editing](Reading-and-Editing)) |

Styles are optional last arguments.

## Paragraph

A paragraph receives runs of text, each with its own formatting. The `Add` methods return
the paragraph, so calls can be chained.

| Method | What it adds |
|---|---|
| `AddText(text, style...)` | a run of text |
| `AddImage(data, style...)` | a picture in the line |
| `AddPageNumber(style...)` | the number of the page, kept up to date by the editor |
| `AddPageCount(style...)` | the total number of pages |
| `AddLink(target, text, style...)` | a link ([Links, notes and contents](Links-Notes-and-Contents)) |
| `AddBookmark(name)` | a place that links can point to |
| `AddFootnote()`, `AddEndnote()` | a note; returns the paragraph of the note |
| `AddComment(author)` | a comment; returns the paragraph of the comment |

```go
body.AddHeading(1, "Inspection report")
body.AddParagraph(lauda.ParagraphStyle{SpaceAfter: lauda.Pt(8)}).
	AddText("Customer: ").
	AddText("Acme Ltd.", lauda.TextStyle{Bold: true, Color: "1565C0"})
```

In the text, `\t` is a tab and `\n` a line break.

## Errors

These methods return no error: the first problem is kept and returned by `Save`.
`doc.Err()` shows it before that.
