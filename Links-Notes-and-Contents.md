# Links, notes and table of contents

## Links and bookmarks

`AddLink(target, text, style...)` takes a web or e-mail address, or `#name` for a bookmark.
`AddBookmark(name)` names a place: the name starts with a letter and has letters, digits
and `_`, up to 40. Two that differ only in case count as the same.

```go
body.AddHeading(1, "Findings").AddBookmark("findings")
body.AddParagraph().
	AddText("See ").
	AddLink("https://example.com", "the manual").
	AddText(" or go back to ").
	AddLink("#findings", "the findings")
```

## Footnotes and endnotes

`AddFootnote()` and `AddEndnote()` put the number there and return the paragraph of the
note.

```go
p := body.AddText("Load measured")
p.AddFootnote().AddText("Fictitious test.")
p.AddEndnote().AddText("Shown at the end of the document.")
```

Notes are accepted only in the body.

## Table of contents

```go
body.AddTOC(lauda.TOCStyle{Title: "Contents", MaxLevel: 2})
```

| `lauda.TOCStyle` | Meaning |
|---|---|
| `Title` | heading above the entries; empty means none |
| `MinLevel` | first level listed; zero means 1 |
| `MaxLevel` | last level listed; zero means 3 |

The entries are the headings of the body, collected when the document is saved, so the
table may come before them. Each entry is a link.

### Page numbers

Lauda does not lay out pages. LibreOffice shows the numbers of an `.odt`. In a `.docx`
they stay empty until the table is updated: in Word, select it and press F9, or ask Word
to offer it on opening:

```go
word, err := docx.New()
if err != nil {
	return err
}
if err := word.SetUpdateFields(true); err != nil { // false takes the request away
	return err
}
```

`SetUpdateFields` belongs to `*docx.Document`. Word asks the reader before updating.
