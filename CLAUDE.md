# Coool TV Lite (better-coooltv)

A lightweight native Android TV client for [coool.tv](https://www.coool.tv), built to run far faster than
the official app on old TVs. Published to GitHub as `3ig/better-coooltv` (public).

Speed on weak hardware is the point of the project. Prefer few dependencies and cheap UI.

## Commands

The JDK isn't on `PATH`, so set `JAVA_HOME` for Gradle. adb is at `~/Library/Android/sdk/platform-tools/adb`.

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
./gradlew :app:compileDebugKotlin                     # quick compile check
ANDROID_SERIAL=<tv-address> ./gradlew :app:installDebug   # install the dev build on a TV
ANDROID_SERIAL=<tv-address> ./gradlew :app:installProfile # non-debuggable, for performance checks
```

There are no automated tests and no emulator, so changes are verified on a real TV (see Testing).

| Build | App ID | Notes |
|---|---|---|
| debug | `dev.bettercoool.tv.debug` | "Coool TV Lite (dev)", version `0.1.0-dev` |
| profile | `dev.bettercoool.tv.debug` | Installs over debug and keeps its pairing. Debug-build frame times are misleading, so measure with this. |
| release | `dev.bettercoool.tv` | Built by CI. Self-updates from GitHub Releases. Pairs separately from the dev build. |

Launch the dev build with `am start -n dev.bettercoool.tv.debug/dev.bettercoool.tv.MainActivity`.

## Stack

Kotlin, Jetpack Compose (`foundation` and `ui` only, with a custom design system, no Material), Media3
ExoPlayer (HLS on a `SurfaceView`), OkHttp + SSE, kotlinx.serialization, Coil. minSdk 24, targetSdk 35.
No DI framework and no navigation library.

## Layout

Everything is under `app/src/main/java/dev/bettercoool/tv/`:

- `MainActivity.kt`: `AppRoot` switches between screens. It also remaps vendor Guide keys.
- `CooolApp.kt`: `AppGraph`, the hand-wired dependencies.
- `data/`
  - `CooolApi`: API client (`https://tvapi.coool.tv/api/v2`).
  - `Catalog`: profiles and channels.
  - `EpgStore`: guide data in 3-hour blocks, about 48 h kept in memory.
  - `PlaybackSession`: stream tokens and server sessions.
  - `SessionStore`: SharedPreferences for tokens and settings.
  - `Updater`: in-app updates.
- `ui/player/`
  - `PlayerController.kt`: all playback logic, shared by both player layouts.
  - `PlayerScreen.kt`: the Modern layout (default).
  - `classic/`: the Classic layout, which copies the old app's player and remote keys in our colours.
    Settings → Player switches between them (`SessionStore.classicPlayer`).
- `ui/home`, `ui/guide`, `ui/settings`, `ui/pairing`, `ui/update`: the other screens.
- `ui/theme/`: `Palette`, `Type`, `Txt`, `FocusCard`, `SnappyScroll`.

`docs/re/` holds the API, auth and app structure specs. `docs/RELEASE.md` covers
signing and releases. `docs/PLAN.md` is the original plan and is partly out of date, so trust the code.

## Conventions

- **Strings:** Bulgarian is the base (`res/values/`), English is `res/values-en/`. Add every string to both.
- **Language:** follow the system language unless the user picks one in Settings. Never force a language.
- **Main colour:** use `Palette.Accent` (user-selectable), never a hard-coded brand colour.
- **Classic sizes:** use `Px`, in pixels of a 1080-line screen, so the layout scales on 720p and 4K UIs.
- **Style:** match the surrounding code. Comments are sparse and explain why.

## Things that bite

**Performance**
- Read animated values only in draw lambdas (`graphicsLayer`, `drawBehind`), never during composition.
- Animate only translation and alpha, and compose overlays only while they're visible.
- While a D-pad key is held, snap instead of animating; this hardware can't keep up with stacked animations.
- The video must stay on a `SurfaceView`: 4K and HDR depend on it.

**Remote keys and focus**
- Holding OK sends repeated key-downs. After a long press opens something, swallow the rest of that press
  (repeats and release), because the Guide acts on OK key-down.
- A `FocusRequester` on a lazy-list item crashes if that item isn't composed. Keep the target scrolled into
  view (see `FilterRow`).
- In Classic, the root `Box` holds focus and handles every key. Its overlays only draw state.

**Playback and updates**
- Network errors retry quietly with backoff ("Connecting…") before an error shows.
- `isNewer` ignores anything after `-`, so `0.3.2-ci.5` never counts as newer than `0.3.2`.
- Android 7.0 lacks Let's Encrypt's ISRG Root X1, so the app bundles it through
  `res/xml/network_security_config.xml`. In-app updates on Android 7.0 need it.

## Testing

Test devices, their addresses and the rules for using them are in a git-ignored file. Keep TV names and
addresses out of tracked files, since this repo is public.

@.local/tv-testing.md

## Commits and releases

- Commit, push or release only when the user asks. Work happens directly on `master`.
- No attribution lines in commit messages.
- User-facing changes go in `CHANGELOG.md` under `## [Unreleased]`.
- Don't build a release locally unless asked. CI builds and signs them.

To release (full details in `docs/RELEASE.md`):

1. Commit the change.
2. Move the Unreleased items into `## [X.Y.Z] - YYYY-MM-DD`, update the links at the bottom, and commit as `Release X.Y.Z`.
3. Push `master`, then push an annotated tag `vX.Y.Z`.
4. CI builds the signed APK and publishes the release. Check that the run passed and the APK is attached.

Version numbers come only from the tag. The release keystore lives outside the repo (`~/.config/better-coooltv/`).
