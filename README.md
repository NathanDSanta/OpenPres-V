# OpenPres Viewer (Android)

> One of the OpenPres repositories: the server is [OpenPres](https://github.com/NathanDSanta/OpenPres).
> The viewer app is released here, on its own ([releases](https://github.com/NathanDSanta/OpenPres-V/releases)).
> For live translation on phones there's the [Translation app](https://github.com/NathanDSanta/OpenPres-T).

A simple viewer for OpenPres: it shows one of the server's screens, as big as it fits, and plays
one of its audio buses. It can't change anything on the server.

## Install

Get `OpenPres-Viewer-X.Y.Z.apk` from the
[latest release](https://github.com/NathanDSanta/OpenPres-V/releases/latest) and open it on the
phone or tablet (Android 7 or newer; allow installing apps from your browser or files app when
Android asks).

The app looks for a newer version when it opens, and offers to download it.

On the server, the admin lets viewers in: Admin → Settings → Server & security → **Viewers**,
with a viewer password of their own or none. Other devices also need "Let managers on other
computers and tablets connect".

## Development

Open the folder in Android Studio, or from a terminal with the Android SDK and JDK 17:

```sh
./gradlew lintDebug testDebugUnitTest   # what the checks run
./gradlew assembleDebug                 # app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease -PversionName=0.8.0
```

A release build is signed with the key in `ANDROID_KEYSTORE_FILE` (with
`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD`) when that is set:
the release workflow takes them from the repository's secrets. Without it, the APK is signed
with a throwaway key, and a new version can only be installed after removing the old one.

### Branches and pull requests

Work on a branch named `feature/…`, `fix/…`, `docs/…`, `chore/…` or `ci/…`, and open the
pull request into `develop` with a title like `feat: …` or `fix: …`. The checks (lint and the
unit tests) run on every pull request; an APK is built only for releases. Betas and stable
releases: [docs/RELEASING.md](docs/RELEASING.md).

## License

OpenPres Viewer is free software, released under the GNU General Public License, version 3 or
(at your option) any later version. The full text is in [LICENSE](LICENSE).

```text
OpenPres Viewer: shows an OpenPres screen and plays one of its audio buses.
Copyright (C) 2026  NathanDSanta

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

The Gradle wrapper (`gradlew`, `gradlew.bat` and `gradle/wrapper/`) is Gradle's and keeps its
own license, the Apache License 2.0.
