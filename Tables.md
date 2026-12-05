# Tables

```go
table := body.AddTable(lauda.TableStyle{Width: lauda.Cm(16), Borders: true})

head := table.AddRow(lauda.RowStyle{Header: true})
head.AddCell(lauda.Cm(6), lauda.CellStyle{Background: "BBDEFB"}).AddText("Item")
head.AddCell(lauda.Cm(10)).AddText("Result")

row := table.AddRow()
row.AddCell(lauda.Cm(6)).AddText("Hoist")
row.AddCell(lauda.Cm(10)).AddText("Approved")
```

## Methods

| Of | Method | What it does |
|---|---|---|
| `Table` | `AddRow(style...)` | appends a row |
| `Table` | `Rows()` | the rows, header rows included |
| `Table` | `Remove()`, `Before()`, `After()` | see [Reading and editing](Reading-and-Editing) |
| `Row` | `AddCell(width, style...)` | appends a cell to a row being built |
| `Row` | `Cells()` | the cells of the row |
| `Row` | `Remove()` | takes the row out |
| `Cell` | all of [`Container`](Writing-Content) | a cell holds paragraphs, pictures, lists and tables |

## TableStyle

| Field | Meaning |
|---|---|
| `Width` | width of the table |
| `Align` | `AlignLeft`, `AlignCenter`, `AlignRight` |
| `Borders` | single lines around the table and its cells |
| `FixedLayout` | column widths stay whatever is typed (always so in `.odt`) |
| `Style` | a table style the document already has (`.docx` only) |

## RowStyle

| Field | Meaning |
|---|---|
| `Height` | minimum height |
| `ExactHeight` | keeps `Height`, hiding what does not fit |
| `Header` | repeated at the top of every page; only for the first rows |
| `NoSplit` | the row is not broken between pages |

## CellStyle

`VAlign` is a `lauda.VAlign` (`VAlignDefault` keeps what there is) and `Direction` a
`lauda.TextDirection`.

| Field | Meaning |
|---|---|
| `ColSpan`, `RowSpan` | how many columns and rows the cell covers |
| `VAlign` | `VAlignTop`, `VAlignMiddle`, `VAlignBottom` |
| `Background` | colour behind |
| `Borders` | lines of this cell; a side at zero follows the table |
| `Margins` | `*lauda.Margins`: space inside the cell, the four together |
| `Direction` | `TextHorizontal`, `TextBottomToTop`, `TextTopToBottom` |

## Merged cells

Add only the cells that are really there: places taken by a `RowSpan` from above are
filled automatically.

```go
t := body.AddTable(lauda.TableStyle{Borders: true})
first := t.AddRow()
first.AddCell(lauda.Cm(4), lauda.CellStyle{RowSpan: 2, VAlign: lauda.VAlignMiddle}).AddText("Workshop")
first.AddCell(lauda.Cm(6)).AddText("Hoist")
t.AddRow().AddCell(lauda.Cm(6)).AddText("Swivel eye")
t.AddRow().AddCell(lauda.Cm(10), lauda.CellStyle{ColSpan: 2}).AddText("Total: 2")
```

## Lines between cells

The line between two cells belongs to both: to remove it from a framed table, say
`lauda.Border{None: true}` on both sides of it.

## Rows of an existing table

```go
for _, block := range body.Blocks() {
	table, ok := block.(lauda.Table)
	if !ok {
		continue
	}
	cells := table.AddRow().Cells() // like the last row, with empty cells
	cells[0].AddText("Total")
	cells[1].AddText("42")
	err := table.Rows()[1].Remove()
	if err != nil {
		return err
	}
}
```

- In a table already in the document, the new row copies the last one. Fill it through
  `Cells()`; `AddCell` there makes `Save` return `lauda.ErrUnsupported`.
- Removing the first row of a merged cell moves the cell down. Removing the last row
  removes the table.
- Inserting a row between others, and columns, is not possible yet.

## Rules

A table needs a row, and each row a cell or a place covered from above, or `Save` returns
`lauda.ErrInvalidStyle`. Overlapping merges and negative sizes give the same error. A
header row after an ordinary one gives `lauda.ErrUnsupported`.
