# Errors and safety

## Two ways errors arrive

Opening, reading, filling and saving return errors. The methods that build content return
none, so calls can be chained: the first problem is kept and returned by `Save` or
`SaveFile`. `Err()` shows it earlier.

```go
body.AddParagraph(lauda.ParagraphStyle{Style: "Remark"}).AddText("Dates count from issue.")
if err := doc.Err(); err != nil {
	return err // such as a style the document does not have
}
```

What can only be judged at the end, such as a table without cells, shows on `Save` alone.

## The errors

Check them with `errors.Is`.

| Error | When |
|---|---|
| `lauda.ErrNotZip` | the file is not a ZIP package |
| `lauda.ErrMalformedXML` | its XML is broken |
| `lauda.ErrDTD` | its XML declares a DTD, which is refused |
| `lauda.ErrTooDeep` | its XML is nested too deeply |
| `lauda.ErrTooLarge` | a size limit was hit |
| `lauda.ErrUnsafeName` | a file inside the package has a dangerous name |
| `lauda.ErrPartNotFound` | a file the package refers to is missing |
| `lauda.ErrWrongFormat` | not the expected format |
| `lauda.ErrEncrypted` | password protected |
| `lauda.ErrInvalidStyle` | a value cannot be written |
| `lauda.ErrUnknownStyle` | the document has no style of that name |
| `lauda.ErrInvalidImage` | not a PNG, JPEG or GIF, or truncated |
| `lauda.ErrInvalidReference` | bad link, bookmark, mark or dead reference |
| `lauda.ErrUnsupported` | the library does not do this for this document |

```go
_, err := docx.Open("file.docx")
switch {
case errors.Is(err, lauda.ErrEncrypted):
	return errors.New("remove the password first")
case errors.Is(err, lauda.ErrWrongFormat), errors.Is(err, lauda.ErrNotZip):
	return errors.New("this is not a Word document")
case err != nil:
	return err
}
```

## Limits for files of strangers

`lauda.Limits` protects against files built to exhaust memory. A zero field keeps the
default, which `lauda.DefaultLimits()` returns.

| Field | Limits | Default |
|---|---|---|
| `MaxPackageSize` | size of the file | 200 MiB |
| `MaxPartSize` | one part, decompressed | 200 MiB |
| `MaxTotalSize` | all parts, decompressed | 500 MiB |
| `MaxEntries` | number of files inside | 10,000 |
| `MaxRatio` | decompressed over compressed | 200 |

```go
doc, err := docx.OpenBytes(data, lauda.WithLimits(lauda.Limits{
	MaxPackageSize: 10 << 20,
	MaxTotalSize:   50 << 20,
}))
```

## Concurrency

A document is not safe for use by several goroutines at once: open one per request.
