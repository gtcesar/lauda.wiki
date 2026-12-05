# Formatting

A zero field of a style means "leave as it is". A style only says what it turns on: it
cannot switch off what a named style already sets. Fill structs by field name, since new
fields may be added in later versions.

## Measures

`lauda.Length` is a measure. Build it with:

| Function | Unit |
|---|---|
| `lauda.Cm(v)` | centimetres |
| `lauda.Mm(v)` | millimetres |
| `lauda.Inch(v)` | inches |
| `lauda.Pt(v)` | points, 1/72 inch |
| `lauda.Px(v)` | screen pixels, 1/96 inch |

Colours are `RRGGBB` strings, with or without `#`, such as `"1565C0"`.

## TextStyle

Its `Position` is a `lauda.TextPosition` and `UnderlineStyle` a `lauda.UnderlineStyle`.

| Field | Meaning |
|---|---|
| `Style` | name of a character style of the document |
| `Font`, `Size` | font name; size in points |
| `Color`, `Background` | colour of the text and behind it |
| `Bold`, `Italic`, `Underline`, `Strike` | |
| `UnderlineStyle` | underlines by itself: `UnderlineDefault` (what `Underline` says), `UnderlineSingle`, `UnderlineDouble`, `UnderlineThick`, `UnderlineDotted`, `UnderlineDashed`, `UnderlineWavy`, `UnderlineWords` |
| `DoubleStrike` | two lines through, instead of `Strike` |
| `Position` | `PositionDefault`, `Superscript`, `Subscript` |
| `Caps`, `SmallCaps` | shown as capitals; the text does not change |
| `LetterSpacing` | opens (or, negative, closes) the space between letters |
| `Hidden` | not shown nor printed; still in the file |
| `Language` | such as `"pt-BR"` or `"en"`, for spelling and hyphenation |

```go
p := body.AddText("Area: 20 m")
p.AddText("2", lauda.TextStyle{Position: lauda.Superscript})
p.AddText(" overdue", lauda.TextStyle{Background: "FFFF00"})
p.AddText(" late", lauda.TextStyle{UnderlineStyle: lauda.UnderlineWavy})
```

## ParagraphStyle

| Field | Meaning |
|---|---|
| `Style` | name of a paragraph style of the document |
| `Align` | `AlignDefault`, `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` |
| `SpaceBefore`, `SpaceAfter` | space around the paragraph |
| `IndentLeft`, `IndentRight` | indents |
| `IndentFirstLine` | first line; negative gives a hanging indent |
| `LineSpacing` | in lines: 1, 1.5, 2 |
| `Tabs` | tab stops |
| `Borders`, `Background` | box around and colour behind |
| `KeepNext`, `KeepLines`, `PageBreakBefore`, `WidowControl` | how it is spread over pages |
| `ContextualSpacing` | no space between paragraphs of the same style |

```go
body.AddParagraph(lauda.ParagraphStyle{
	IndentLeft:      lauda.Cm(1.5),
	IndentFirstLine: lauda.Cm(-1.5),
	LineSpacing:     1.5,
}).AddText("1.\tFirst clause of the contract.")
```

## Tabs

`lauda.Tab` has the fields below; `Align` is a `lauda.TabAlign` and `Leader` a
`lauda.TabLeader`.

| Field | Meaning |
|---|---|
| `Position` | from the left margin of the page |
| `Align` | `TabLeft`, `TabCenter`, `TabRight`, `TabDecimal` |
| `Leader` | `LeaderNone`, `LeaderDots`, `LeaderDashes`, `LeaderLine` |
| `Separator` | decimal separator of `TabDecimal` in `.odt`; a `.docx` follows the language of the editor |

```go
columns := lauda.ParagraphStyle{Tabs: []lauda.Tab{
	{Position: lauda.Cm(11), Align: lauda.TabRight, Leader: lauda.LeaderDots},
	{Position: lauda.Cm(15), Align: lauda.TabDecimal, Separator: ','},
}}
body.AddParagraph(columns).AddText("Inspection\t3 un\t1.250,50")
```

Word for the web shows a decimal tab as a left one.

## Borders

`lauda.Border` is one line: `Width` (0.25 to 12 points), `Color`, and `None` to remove a
line that a style draws. `lauda.Borders` has `Top`, `Bottom`, `Left` and `Right`.
`lauda.AllBorders(b)` is the same line on the four sides.

```go
body.AddParagraph(lauda.ParagraphStyle{
	Borders:    lauda.AllBorders(lauda.Border{Width: lauda.Pt(1), Color: "1565C0"}),
	Background: "E3F2FD",
}).AddText("Read before signing.")
```

Consecutive paragraphs with the same borders are shown in a single box.
