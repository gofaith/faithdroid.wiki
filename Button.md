# Button
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).DeferShow().Size(-2, -2).Append(
		Button(a).Text("enabled").SetId("bt"),
		Button(a).Text("toggle").OnClick(func() {
			bt := GetButtonById("bt")
			if bt.GetText() == "enabled" {
				bt.Enabled(false)
				bt.Text("disabled")
			} else {
				bt.Enabled(true)
				bt.Text("enabled")
			}
		}))
}

```