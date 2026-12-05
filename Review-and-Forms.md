# Review and forms

## Comments

`Paragraph.AddComment(author)` comments on what the paragraph holds so far and returns the
paragraph of the comment. Comments are accepted only in the body.

```go
body.AddText("Rejected").AddComment("Anna").AddText("Check the measurement.")

comments, err := doc.Comments()
if err != nil {
	return err
}
for _, c := range comments { // lauda.Comment: Author, Date, Text
	fmt.Println(c.Author, c.Date, c.Text)
}
n, err := doc.RemoveComments()
```

## Tracked changes

| Method | What it does |
|---|---|
| `Changes()` | the pending changes |
| `AcceptChanges()` | makes them all final |
| `RejectChanges()` | undoes them all |

A `lauda.Change` has `Kind` (`lauda.Insertion`, `lauda.Deletion` or `lauda.Formatting`, of
type `lauda.ChangeKind`), `Author`, `Date` and `Text`.

```go
changes, err := doc.Changes()
if err != nil {
	return err
}
for _, c := range changes {
	if c.Kind == lauda.Deletion {
		fmt.Println(c.Author, "removed", c.Text)
	}
}
n, err := doc.AcceptChanges() // or doc.RejectChanges()
```

If one change cannot be undone, `RejectChanges` touches nothing. Lauda does not record new
tracked changes.

## Content controls (`.docx`)

Content controls are the form fields of Word, so these methods belong to `*docx.Document`.

| Method | What it does |
|---|---|
| `Controls()` | lists them, as `[]docx.Control` |
| `SetControl(name, value)` | fills every control whose tag or title is `name` |

A `docx.Control` has `Tag`, `Title`, `Type` and `Text`.

```go
form, err := docx.Open("form.docx")
if err != nil {
	return err
}
controls, err := form.Controls()
if err != nil {
	return err
}
for _, c := range controls {
	fmt.Println(c.Tag, c.Title, c.Type, c.Text)
}
n, err := form.SetControl("customer", "Acme Ltd.")
```

Text, rich text, date and list controls can be filled. The others, and controls bound to
data, give `lauda.ErrUnsupported`, and then nothing changes. Controls cannot be created.

The values of `docx.ControlType` are `ControlRichText`, `ControlText`, `ControlDate`,
`ControlComboBox`, `ControlDropDownList`, `ControlPicture`, `ControlCheckbox`,
`ControlDocPartObj`, `ControlDocPartList`, `ControlGroup`, `ControlCitation`,
`ControlEquation`, `ControlBibliography`, `ControlRepeatingSection` and
`ControlRepeatingSectionItem`. A file may hold one that is not listed.
