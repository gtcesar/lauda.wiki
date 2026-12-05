# Reading and editing

## Walking through a document

`Blocks()` lists the paragraphs and tables of the body, a cell, a header or a footer. Each
`lauda.Block` is a `lauda.Paragraph` or a `lauda.Table`.

```go
for _, block := range body.Blocks() {
	switch b := block.(type) {
	case lauda.Paragraph:
		fmt.Println(b.HeadingLevel(), b.Style(), b.Text())
	case lauda.Table:
		for _, row := range b.Rows() {
			for _, cell := range row.Cells() {
				fmt.Println(len(cell.Blocks())) // a cell is a Container too
			}
		}
	}
}
```

Content controls, sections and lists are looked into. Deleted text of tracked changes and
generated entries of a table of contents are left out. Walking changes nothing.

| Method of `Paragraph` | What it returns |
|---|---|
| `Text()` | what the paragraph reads as |
| `Style()` | name of its style, `""` for the default |
| `HeadingLevel()` | 1 to 9 for a heading, 0 otherwise |

## Changing

| Method | Of | What it does |
|---|---|---|
| `Remove()` | paragraph, table | takes it out |
| `Before()`, `After()` | paragraph, table | a `Container` that writes at that place |
| `Replace(old, new)` | paragraph | changes text, keeping the formatting; returns how many |
| `SetText(text, style...)` | paragraph | new content with the formatting of the old one |
| `SetStyle(style)` | paragraph | changes the formatting of the paragraph |

The `Add` methods also work on what you found: `AddText` appends to a paragraph.

```go
for _, block := range body.Blocks() {
	p, ok := block.(lauda.Paragraph)
	if !ok {
		continue
	}
	var err error
	switch p.Text() {
	case "Draft":
		err = p.Remove()
	case "Annex":
		var after lauda.Container
		if after, err = p.After(); err == nil {
			after.AddText("Added right below the title.")
		}
	default:
		_, err = p.Replace("Acme", "Globex")
	}
	if err != nil {
		return err
	}
}
```

- `Remove` and `SetText` return `lauda.ErrUnsupported`, changing nothing, when the block
  holds something that would be lost: a picture, a note, a comment, a tracked change, a
  typed page break or half of a field or bookmark. `Remove` also refuses the end of a
  section; `SetText`, content controls.
- `SetText` drops the links and fields of the old text and keeps the bookmarks.
- `SetStyle` cannot turn something off.
- `Replace` does not reach across a line break, a tab or a field.
- A reference to removed content is dead: it gives `lauda.ErrInvalidReference`.

For rows of a table, see [Tables](Tables).

## Properties

`Properties()` reads and `SetProperties` writes what editors show about the document.

| `lauda.Properties` | |
|---|---|
| `Title`, `Subject`, `Author`, `Description` | text |
| `Keywords` | separated by commas |
| `Created`, `Modified` | `time.Time` |

```go
properties, err := doc.Properties()
if err != nil {
	return err
}
fmt.Println(properties.Title, properties.Author)
err = doc.SetProperties(lauda.Properties{Title: "Inspection 042", Author: "Acme Ltd."})
```

An empty field keeps what the document has.
