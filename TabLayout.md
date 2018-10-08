```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).Size(-2, -2).DeferShow().Append(
		TabLayout(a).Size(-2, -1).SetId("tabs").Tabs(
			Tab("message").IconSrc("drawable://add"),
			Tab("me").IconSrc("drawable://add")),
		ViewPager(a).Size(-2, -2).SetId("vp").BindTabLayoutById("tabs").Pages(
			Page(func() IView {
				return TextView(a).Text("message")
			}),
			Page(func() IView {
				return TextView(a).Text("me")
			})))
}
```