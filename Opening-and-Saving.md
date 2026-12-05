# Opening and saving

## The three packages

| Package | What it has |
|---|---|
| `github.com/gtcesar/lauda` | the interfaces, styles, measures, options and errors |
| `github.com/gtcesar/lauda/docx` | Word documents |
| `github.com/gtcesar/lauda/odt` | OpenDocument text |

## Creating and opening

`docx` and `odt` have the same four functions. Each returns a `*Document`.

| Function | What it does |
|---|---|
| `New()` | an empty document: A4, 2 cm margins, Calibri 11 |
| `Open(path, options...)` | reads from a file |
| `OpenBytes(data, options...)` | reads bytes already in memory |
| `OpenReader(r, size, options...)` | reads from any `io.ReaderAt` |

```go
empty, err := docx.New()
fromFile, err := docx.Open("report.docx")
fromMemory, err := odt.OpenBytes(data)
```

## Saving

| Method | What it does |
|---|---|
| `SaveFile(path)` | writes to a file |
| `Save(w)` | writes to any `io.Writer` |

```go
func download(w http.ResponseWriter, r *http.Request) {
	doc, err := docx.Open("template.docx")
	if err != nil {
		http.Error(w, "cannot open the template", http.StatusInternalServerError)
		return
	}
	if _, err := doc.SetValue("customer", "Acme Ltd."); err != nil {
		http.Error(w, "cannot fill the template", http.StatusInternalServerError)
		return
	}
	var file bytes.Buffer // nothing is sent if saving fails
	if err := doc.Save(&file); err != nil {
		http.Error(w, "cannot write the document", http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", "application/vnd.openxmlformats-officedocument.wordprocessingml.document")
	w.Header().Set("Content-Disposition", `attachment; filename="proposal.docx"`)
	file.WriteTo(w)
}
```

For `.odt` the content type is `application/vnd.oasis.opendocument.text`.

## One code for both formats

Two interfaces describe what both packages return:

- `lauda.Document`: open, read, fill values, review and save.
- `lauda.Editor`: everything in `Document` plus writing and changing content.

```go
func write(doc lauda.Editor) error {
	body, err := doc.Body()
	if err != nil {
		return err
	}
	body.AddText("Written in " + string(doc.Format()))
	return doc.Err()
}
```

Only Lauda implements its interfaces, so they can gain methods in new versions. For a test
double, embed the interface in a struct and define the methods you use.

## What every document can tell

| Method | What it returns |
|---|---|
| `Format()` | `lauda.DOCX` or `lauda.ODT` |
| `Text()` | the text, one paragraph per line, with headers, footers and notes |
| `Parts()` | the names of the files inside the package |
| `Part(name)` | a copy of one of them, as it would be saved |
| `Err()` | the first problem found while building content, see [Errors and safety](Errors-and-Safety) |

## Options

An option is a `lauda.Option`, given to `Open`, `OpenBytes` or `OpenReader`.

| Option | What it does |
|---|---|
| `lauda.WithDelimiters(opening, closing)` | how the marks of a template are written, see [Templates](Templates) |
| `lauda.WithLimits(limits)` | the safety limits, see [Errors and safety](Errors-and-Safety) |

```go
doc, err := docx.Open("template.docx", lauda.WithDelimiters("{{", "}}"))
```

## What is kept

Lauda edits the XML of the file itself and rewrites only what changed. What it does not
understand is written back as it was.
