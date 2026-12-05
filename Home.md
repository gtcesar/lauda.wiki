# Lauda

Word (`.docx`) and OpenDocument (`.odt`) documents in pure Go: fill templates, write
reports, change and review documents. Standard library only, one API for both formats.

```bash
go get github.com/gtcesar/lauda
```

Go 1.24 or newer.

```go
doc, err := docx.Open("template.docx") // odt.Open works the same way
if err != nil {
	return err
}
if _, err := doc.SetValue("customer", "Acme Ltd."); err != nil {
	return err
}
return doc.SaveFile("proposal.docx")
```

## Guide

| Page | What is there |
|---|---|
| [Opening and saving](Opening-and-Saving) | creating, opening, saving, options, serving over HTTP |
| [Templates](Templates) | marks, values, pictures, blocks, repeating rows and blocks |
| [Writing content](Writing-Content) | the body, paragraphs, headings, page numbers |
| [Formatting](Formatting) | text, paragraphs, tabs, borders, measures |
| [Tables](Tables) | tables, rows, cells, merging |
| [Lists and styles](Lists-and-Styles) | bullets, numbering, named styles |
| [Images](Images) | sizes, floating images, watermarks |
| [Pages and sections](Pages-and-Sections) | paper, margins, columns, headers, footers |
| [Links, notes and contents](Links-Notes-and-Contents) | links, bookmarks, footnotes, table of contents |
| [Reading and editing](Reading-and-Editing) | walking through a document, changing it, properties |
| [Review and forms](Review-and-Forms) | comments, tracked changes, content controls |
| [Errors and safety](Errors-and-Safety) | errors, limits, concurrency |
| [Differences between formats](Format-Differences) | what only one format does, package details |
| [API index](API-Index) | every exported name and where it is explained |

The examples leave out imports and, for brevity, some error handling. They assume:

```go
import (
	"github.com/gtcesar/lauda"
	"github.com/gtcesar/lauda/docx"
	"github.com/gtcesar/lauda/odt"
)
```

with `doc` an open document and `body` what `doc.Body()` returned. The reference generated
from the code is at [pkg.go.dev](https://pkg.go.dev/github.com/gtcesar/lauda).
