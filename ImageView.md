# ImageView

```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).DeferShow().Size(-2, -2).Append(
		ImageView(a).Size(-2, -1).Src("https://avatars2.githubusercontent.com/u/38978951?s=200&v=4"),
		ImageView(a).Size(-2, -1).CachedSrc("https://avatars2.githubusercontent.com/u/38978951?s=200&v=4"))
}
```