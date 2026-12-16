# BetterSearch

This is an Android app developed with Jetpack Compose that provides a better search feeling:

- Select your preferred search engine
- Enjoy suggestions from your selected engine
- The results open in your default browser

_If you want, uninstall/disable all search apps (e.g. Google, DuckDuckGo, Ecosia, Brave, Bing, ...),
which should lead to this app being opened after tapping the default search bar on your home
screen._

## Install the app

The Android CI workflow builds an installable debug APK and publishes it as the
`bettersearch-debug-apk` artifact. Download the artifact from the latest successful run on the
[Actions page](https://github.com/ak1495301/bettersearch/actions/workflows/android.yml).

To build locally, run `./gradlew assembleDebug`. The APK is written to
`app/build/outputs/apk/debug/app-debug.apk`.
