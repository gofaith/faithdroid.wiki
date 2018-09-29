# TextView
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	l := LinearLayout(a)
	defer l.Show()
	l.Size(-2, -2).Append(
		TextView(a).Text("text").Size(-2, -1).BackgroundColor(Colors.TealLight).TextSize(30).TextColor(Colors.White).Foreground(Colors.RippleEffect))
}
```
