# Local setup

This branch, `jukebox`, runs the fork from its source tree. It sits on top of
`feat/mpris-open-uri`, which holds only the patches meant for upstream:

- `20-mpris-open-uri.patch`: `OpenUri` plays a deezer.com track, album,
  playlist or artist link;
- `21-mpris-playlists.patch`: the MPRIS `Playlists` interface lists the
  user's playlists and plays one;
- `22-hide-session-tokens.patch`: the logs no longer print session tokens.

[jukebox](../../jukebox) drives the app through the first two.

## Why this app

The `deezer-lite-player` snap wraps the website in Electron. Its media keys
called `window.dzPlayerControl.next()`, which the page never defines, and it
disabled Chromium's `HardwareMediaKeyHandling`, so no MPRIS player showed up.
deezer-linux repackages the official app, with offline downloads, and has 2
active maintainers.

## Build and run

```sh
brew install sevenzip                     # 7z, to unpack the Windows installer
make patch-new                            # downloads, patches, installs into app/
ln -s "$PWD/local/deezer-native" ~/.local/bin/deezer-native
deezer-native                             # or "Deezer (fork deezer-linux)" in the app grid
```

`dev.aunetx.deezer.desktop` registers the app as the `deezer://` handler,
which the login flow needs: copy it into `~/.local/share/applications/` and run
`xdg-mime default dev.aunetx.deezer.desktop x-scheme-handler/deezer`. The file
name matches the app's `desktopName`, so the dock groups its window under the
launcher instead of showing a second icon. If the browser does not hand the
link over, copy the "Ouvrir Deezer" link and run `deezer-native "$(wl-paste)"`.

The app runs with `--no-sandbox`: Ubuntu blocks Chromium's unprivileged
sandbox unless `chrome-sandbox` is setuid root.

## After an upstream release

```sh
git fetch upstream
git rebase upstream/master feat/mpris-open-uri
git rebase feat/mpris-open-uri jukebox
make patch-new
```
