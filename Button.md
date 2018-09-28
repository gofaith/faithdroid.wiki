# Button
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).Size(-2, -2).Append(
		Button(a).SetId("bt1").Text("enabled").Size(-2, -1),
		Button(a).Text("disable it").Size(-1, -1).OnClick(func() {
			bt1 := GetButtonById("bt1")
			if bt1.GetText() == "enabled" {
				bt1.Enabled(false).Text("disabled")
			} else {
				bt1.Enabled(true).Text("enabled")
			}
		}),
	).Show()
}

```