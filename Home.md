# Get started

- [中文文档](https://github.com/gofaith/faithdroid/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)
---
- [Preparation](#preparation)
- [Installation](#installation)
- [Build & Run your first Faithdroid App](#build--run-your-first-faithdroid-app)
- [Links](#links)

# Preparation

- 1.Install [Go](https://golang.org)
- 2.Install your favorite IDE for Go
- 3.Install [Android Studio](https://developer.android.com/studio/) and Android SDK
- 4.Install [Android NDK](https://developer.android.com/ndk/)
- 5.Install [Go Mobile](https://github.com/golang/mobile)

# Installation
    go get github.com/gofaith/faithdroid

# Build & Run your first Faithdroid App

Open file `$GOPATH/src/github.com/gofaith/faithdroid/main.go`

Rewrite it with following code
```go
package faithdroid

func (a *MainActivity) OnCreate() {
	LinearLayout(a).DeferShow().Size(-2, -2).Append(
		TextView(a).SetId("text").Text("text view"),
		Button(a).Size(-2, -1).Text("change text").OnClick(func() {
			GetTextViewById("text").Text("text changed")
		}))
}
```
Run command blow：

    gomobile bind --target=android -o $GOPATH/src/github.com/gofaith/faithdroid/example-android-project/faithdroid/faithdroid.aar github.com/gofaith/faithdroid

Open this Android project with Android Studio ：`$GOPATH/src/github.com/gofaith/faithdroid/example-android-project`

Then do the same things you do with Android Studio:

- 1.Build an .apk file

Click menu Build->Build Apk

- 2.Run

Click the button with "Run" icon

# Links