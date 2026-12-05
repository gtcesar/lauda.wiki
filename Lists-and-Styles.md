# Lists and styles

## Lists

```go
steps := body.AddList(lauda.ListStyle{Kind: lauda.Numbers})
steps.AddItem().AddText("Replace the swivel eye.")
steps.AddItem(1).AddText("Use the same maker.") // one level in
```

`List.AddItem(level...)` returns the paragraph of the item. Levels go from 0 to 8. Each
`AddList` counts on its own.

### ListStyle

`Kind` is a `lauda.ListKind`.

| Field | Meaning |
|---|---|
| `Kind` | `lauda.Bullets` (default) or `lauda.Numbers` |
| `Start` | first number; refused when the first level is a bullet |
| `Levels` | `[]lauda.ListLevel`, from the outermost |

### ListLevel

| Field | Meaning |
|---|---|
| `Bullet` | one character |
| `Format` | `FormatDecimal`, `FormatLowerRoman`, `FormatUpperRoman`, `FormatLowerLetter`, `FormatUpperLetter`, or `FormatDefault` |
| `Pattern` | text around the number, `%` standing for it; `"%."` if empty |
| `Parents` | the numbers of the outer levels come first, as in 1.2.3; a level with a bullet stops them |
| `Start` | first number of this level |
| `Indent` | where the text starts, from the margin |

```go
list := body.AddList(lauda.ListStyle{Kind: lauda.Numbers, Levels: []lauda.ListLevel{
	{Format: lauda.FormatUpperRoman, Pattern: "Chapter %", Indent: lauda.Cm(3)},
	{Format: lauda.FormatDecimal, Parents: true, Indent: lauda.Cm(4)}, // I.1.
	{Bullet: "–"},
}})
list.AddItem().AddText("Scope")
```

## Named styles

| Method of the document | What it does |
|---|---|
| `DefineStyle(style)` | stores a style, replacing one of the same name |
| `Styles()` | the styles the document has, as `[]lauda.StyleInfo` |
| `SetDefaultText(style)` | base formatting of the document |

### NamedStyle

| Field | Meaning |
|---|---|
| `Name` | how you refer to it |
| `BasedOn` | style it inherits from |
| `Next` | style of the paragraph that follows when typing |
| `Character` | a style for runs of text instead of paragraphs |
| `Paragraph`, `Text` | the formatting |
| `Level` | 1 to 9 makes it a heading, listed in the table of contents |

```go
if err := doc.SetDefaultText(lauda.TextStyle{Font: "Arial", Size: 11}); err != nil {
	return err
}
if err := doc.DefineStyle(lauda.NamedStyle{
	Name:      "Remark",
	Paragraph: lauda.ParagraphStyle{IndentLeft: lauda.Cm(0.5)},
	Text:      lauda.TextStyle{Italic: true, Color: "757575"},
}); err != nil {
	return err
}
body.AddParagraph(lauda.ParagraphStyle{Style: "Remark"}).AddText("Dates count from issue.")

styles, err := doc.Styles()
if err != nil {
	return err
}
for _, s := range styles {
	fmt.Println(s.ID, s.Name, s.Character)
}
```

- A style is found by its name or id. An unknown one gives `lauda.ErrUnknownStyle`.
- The built in headings are "Heading 1" to "Heading 9" in both formats.
- `SetDefaultText` is the base: styles that set a font or size still win.
- Defining new **table** styles is not possible yet.
