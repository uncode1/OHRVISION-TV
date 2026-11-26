# OHRVISION TV — downloads

Installable builds of the OHRVISION TV app. This repository holds release assets only; the
source is maintained in a private repository.

## Android (phone, tablet, Android TV, Google TV, Android boxes)

Download the newest APK from [Releases](../../releases/latest) —
`OHRVISION-TV-android.apk` — then:

- **Phone or tablet:** open the file and allow "install unknown apps" when Android asks.
- **Android TV / Google TV:** install *Downloader* from the Play Store, enter the APK link
  from the release page, and confirm the install prompt.

The app can install its own updates: **Account → App updates → Check for updates**
downloads the next build and hands it to Android's installer, with no browser involved.

Because the APK is signed with a development key, installing over a build signed with a
different key fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`. Uninstall the old copy
first if that happens.

## Smart TVs (WebOS, VidaaOS, Tizen)

`OHRVISION-TV-web.zip` is the web bundle: unzip it to any static host and open the URL in
the television's browser.

## iPhone and iPad

An installable `.ipa` needs an Apple Developer signing certificate; none is published here
yet.
