# Clipboard
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).DeferShow().Size(-2, -2).Append(
		TextView(a).SetId("tv1").Size(-2, -1),
		EditText(a).Size(-2, -1).SetId("et"),
		Button(a).Size(-2, -1).Text("copy to clipboard").OnClick(func() {
			Clipboard(a).ClipData(GetEditTextById("et").GetText())
			ShowToast(a, "copied !")
		}))
	Clipboard(a).OnChange(func() {
		GetTextViewById("tv1").Text(Clipboard(a).GetClipData())
	})
}
```