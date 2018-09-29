# CheckBox
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	var c1, c2 bool
	LinearLayout(a).DeferShow().Size(-2, -2).Append(
		CheckBox(a).Text("c1").LayoutGravity(Gravitys.CenterHorizontal).OnCheckedChangeListener(func(b bool) {
			c1 = b
		}),
		CheckBox(a).Text("c2").SetId("checkbox2").LayoutGravity(Gravitys.CenterHorizontal).OnCheckedChangeListener(func(b bool) {
			c2 = b
		}),
		Button(a).Size(-2, -1).Text("show").OnClick(func() {
			ShowToast(a, SPrintf(c1, GetCheckBoxById("checkbox2").IsChecked()))
		}))
}
```