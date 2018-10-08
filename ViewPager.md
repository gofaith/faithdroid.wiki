```go
package faithdroid

func (a *MainActivity) OnCreate() {
	ViewPager(a).Pages(
		Page(func() IView {
			return TextView(a).Text("page one")
		}),
		Page(func() IView {
			return TextView(a).Text("page two")
		}),
	).Show()
}
```
or
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).Size(-2, -2).DeferShow().Append(
		Button(a).Text("switch to 2").OnClick(func() {
			GetViewPagerById("vp").CurrentItem(1, true)
		}),
		ViewPager(a).SetId("vp").Size(-2, -2).OnGetPage(
			func(pos int) IView {
				return TextView(a).Text(SPrintf(pos))
			},
			func() int {
				return 3
			}).OnPageSelected(func(i int) {
			ShowToast(a, SPrintf(i))
		}))
}
```