# Templates

A template is an ordinary document, made in Word or LibreOffice, with marks such as
`${customer}` where something goes. Marks that the editor split into pieces are still found.
Body, headers, footers, tables, text boxes, notes and comments are covered.

## Methods

| Method | What it does |
|---|---|
| `Variables()` | names of the marks, without repeats, including the `/name` that closes a block |
| `SetValue(name, value)` | fills every `${name}` with text |
| `SetValues(map)` | fills several marks in a single pass |
| `SetInline(name, build)` | formatted text, links and more where the mark is |
| `SetImage(name, data, style...)` | a picture where the mark is |
| `SetBlock(name, build)` | any content in place of a mark alone in its paragraph |
| `RepeatRow(mark, times, fill)` | repeats the table row that holds the mark |
| `RepeatBlock(name, times, fill)` | repeats what is between `${name}` and `${/name}` |

The `Set` and `Repeat` methods return how many places were filled or repeated, so zero
tells that the mark was not there.

## Values

```go
names, err := doc.Variables()
n, err := doc.SetValue("customer", "Acme Ltd.")
n, err = doc.SetValues(map[string]string{
	"number": "042/2026",
	"notes":  "First line\nSecond line", // "\n" is a line break
})
```

A value takes the formatting of the mark. Values are escaped. A value that looks like a
mark is not filled again in the same call, but a later call does fill it, so give all
values at once when they come from users.

## Formatted text in a line

```go
n, err := doc.SetInline("verdict", func(p lauda.Paragraph) {
	p.AddText("Rejected", lauda.TextStyle{Bold: true, Color: "C00000"})
	p.AddText(" (see ")
	p.AddLink("#appendix", "the appendix")
	p.AddText(")")
})
```

- The text around the mark stays, in the same paragraph.
- What is added starts with the formatting of the mark; your `TextStyle` adds to it.
- `build` runs once for each place. Its paragraph is valid only while it runs.
- With `nil`, or if nothing is added, the mark is just removed.

## Pictures

```go
n, err := doc.SetImage("photo", photo, lauda.ImageStyle{Width: lauda.Cm(6)})
```

See [Images](Images) for sizes and floating pictures.

## Blocks

The mark must be the whole text of its paragraph. The paragraph is replaced by what
`build` adds to a [`Container`](Writing-Content):

```go
n, err := doc.SetBlock("items", func(c lauda.Container) {
	list := c.AddList()
	list.AddItem().AddText("First")
	list.AddItem().AddText("Second")
})
```

If the paragraph also holds a picture, a note, a comment, a bookmark or something else
that would be lost, `SetBlock` returns `lauda.ErrUnsupported` and changes nothing.

## Repeating a row

The template has the row once, such as `${item.name}` in one cell and `${item.photo}` in
the next:

```go
n, err := doc.RepeatRow("item.name", len(items), func(i int, row lauda.Fragment) error {
	if _, err := row.SetValue("item.name", items[i].Name); err != nil {
		return err
	}
	_, err := row.SetImage("item.photo", items[i].Photo, lauda.ImageStyle{Width: lauda.Cm(4)})
	return err
})
```

- Zero times removes the row, and the table if no row is left.
- Rows joined by a vertical merge are one group, repeated as a whole.
- With nested tables, the innermost row is repeated.

## Repeating or hiding a block

Put the content between a paragraph `${test}` and a paragraph `${/test}`:

```go
doc.RepeatBlock("test", len(tests), fill) // a copy for each
doc.RepeatBlock("annex", 0, nil)          // removes the content
doc.RepeatBlock("annex", 1, nil)          // keeps it and removes only the two marks
```

## Fragment

`fill` receives a `lauda.Fragment`: one copy. It has `SetValue`, `SetValues`, `SetInline`,
`SetImage`, `SetBlock`, `RepeatRow` and `RepeatBlock`, limited to that copy, so repetitions
can be nested. It works only while `fill` runs.

```go
doc.RepeatBlock("area", len(areas), func(i int, area lauda.Fragment) error {
	if _, err := area.SetValue("area.name", areas[i].Name); err != nil {
		return err
	}
	_, err := area.RepeatRow("item.name", len(areas[i].Items), func(j int, row lauda.Fragment) error {
		_, err := row.SetValue("item.name", areas[i].Items[j])
		return err
	})
	return err
})
```

- If `fill` returns an error, the content stays as it was.
- Fill the values of the whole document **before** repeating.
- A mark left empty by `fill` stays in every copy.
- Bookmarks stay in the first copy only.
- A merged cell does not grow with the copies.
- Content holding a note, a comment, a tracked change, the end of a section or half of a
  field or bookmark cannot be copied: `lauda.ErrUnsupported`.

## Other delimiters

```go
doc, err := docx.Open("template.docx", lauda.WithDelimiters("{{", "}}"))
```

Marks are then `{{name}}`, and blocks end with `{{/name}}`. Neither delimiter may be empty
or hold a line break or a tab: opening returns `lauda.ErrInvalidReference`.
