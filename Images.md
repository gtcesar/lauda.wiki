# Images

PNG, JPEG and GIF, given as bytes.

| Method | Where the picture goes |
|---|---|
| `Container.AddImage(data, style...)` | in a new paragraph |
| `Paragraph.AddImage(data, style...)` | in the line |
| `SetImage(name, data, style...)` | where `${name}` is |

```go
photo, err := os.ReadFile("photo.jpg")
if err != nil {
	return err
}
body.AddImage(photo, lauda.ImageStyle{Width: lauda.Cm(6)})
n, err := doc.SetImage("photo", photo, lauda.ImageStyle{Height: lauda.Cm(4)})
```

## ImageStyle

| Field | Meaning |
|---|---|
| `Width`, `Height` | size |
| `Stretch` | use exactly both, even if it distorts |
| `Wrap` | how text goes around: see below |
| `X`, `Y` | position of a floating image |
| `FromPage` | measure from the corner of the sheet |
| `Align` | `AlignLeft`, `AlignCenter`, `AlignRight`, instead of `X` |
| `VAlign` | `VAlignTop`, `VAlignMiddle`, `VAlignBottom` of the sheet, instead of `Y`; needs `FromPage` |

## Size

- With no size, the picture keeps its pixel size at 96 dpi, reduced to fit the column of its section.
- With only `Width` or `Height`, the proportion is kept.
- With both, it fits inside that box, unless `Stretch` is set.
- The same picture used many times is stored once. Photos are not resampled.

## Floating images

`Wrap` is a `lauda.ImageWrap`.

| `Wrap` | Result |
|---|---|
| `WrapInline` | in the line, like a large character (default) |
| `WrapSquare` | text on both sides |
| `WrapTopBottom` | text only above and below |
| `WrapBehind` | behind the text |
| `WrapFront` | over the text |

```go
p := body.AddParagraph()
p.AddImage(photo, lauda.ImageStyle{Width: lauda.Cm(4), Wrap: lauda.WrapSquare, Align: lauda.AlignRight})
p.AddText("The text goes around the picture.")
```

`X` and `Y` count from the column and the paragraph or, with `FromPage`, from the corner
of the sheet. The position fields on an inline image give `lauda.ErrInvalidStyle`.

## Watermark

A watermark is an image behind the text of a header:

```go
section, err := doc.Section()
if err != nil {
	return err
}
header, err := section.Header()
if err != nil {
	return err
}
header.AddImage(photo, lauda.ImageStyle{
	Wrap: lauda.WrapBehind, FromPage: true, Align: lauda.AlignCenter, VAlign: lauda.VAlignMiddle,
})
```

The picture is not made paler: give a faded one. First and even page headers need their
own.
