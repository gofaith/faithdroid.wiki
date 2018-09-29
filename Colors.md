# Colors
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).DeferShow().Size(-2, -2).BackgroundColor(Colors.Teal).Append(
		Button(a).Text("flat button").BackgroundColor(Colors.Transparent).TextColor(Colors.Cyan).Foreground(Colors.RippleEffect),
		ImageView(a).Size(-2, -2).MarginAll(30).BackgroundColor(Colors.White).Foreground(Colors.RippleEffect).Elevation(16).Src(`https://img-prod-cms-rt-microsoft-com.akamaized.net/cms/api/am/imageFileData/RE2mupw?ver=8a53&q=90&m=6&h=201&w=358&b=%23FFFFFFFF&l=f&o=t&aim=true`))
}
```