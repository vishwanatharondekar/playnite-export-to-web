# Export Library to Web

A [Playnite](https://playnite.link/) extension that publishes your game library as a web page that stays up to date: browse, filter and sort by store, genre, tags and play stats, on any device, and share the link.

Based on [Playnite Library Exporter](https://github.com/Dawnflare/PlayniteLibraryExport) by Dawnflare (MIT). Use that extension if you want local JSON, text, Markdown or CSV files instead.

It uploads to [My Playnite Library](https://www.myplaynitelibrary.com), whose code lives in a separate repository ([playnite-library](https://github.com/vishwanatharondekar/playnite-library)).

## Getting started

1. Install the extension (see [Install](#install)) and restart Playnite.
2. Open `Extensions -> Export Library to Web -> Link web library account...`, or click **Link account...** in the extension's settings.
3. A browser window opens. Sign in, choose your handle the first time, check the code matches the one Playnite shows, and click **Link**.
4. Your library uploads within a few seconds and is public at `https://<server>/u/<handle>`.

Each PC links separately; manage linked PCs, your handle and search engine visibility from **Manage on website**.

## What gets uploaded, and when

Uploads happen automatically (unless turned off in settings):

| When | Delay |
| --- | --- |
| Playnite starts | 5 s |
| Playnite finishes a library update | 5 s |
| A game session ends (playtime, last played) | 10 s |
| Games are edited, added or removed (tags, favourites, hiding, …) | 30 s after the last change |

Bursts of changes upload once, and unchanged libraries are not re-sent. `Upload to web library now` uploads immediately.

- **Uploaded:** each game's name, store and store ID, platforms, genres, tags, features, categories, playtime, last played, added/modified dates, release date, installed/favourite/hidden flags and completion status, and the name of the status Playnite gives new games.
- **Never uploaded:** install folders.
- **Not uploaded by default:** hidden games (`Include hidden games` in settings).
- **Not uploaded when the visual novel filter is on:** games with a tag or genre named `visual novel`.

The link is stored per Windows user in the extension's data folder, encrypted with Windows DPAPI. `Unlink this PC` revokes it on the server too.

## Play next

Mark a game **Play next** on your web library (from a game's page or the Play next tab, say on your phone) and it's waiting in Playnite when you sit down:

- The game gets a `Play next` tag, and a `Play next` filter preset shows the marked games (also among full screen mode's quick filters). The preset is created once; delete it and it stays deleted.
- If a newly marked game isn't installed, Playnite asks once whether to install it.
- Launching a marked game takes it off the list: the tag is removed. A `Play next` tag you add by hand stays.
- Unmarking a game on the website removes its tag.

Marks arrive after the extension's next upload: on startup, after a game session or an edit. There is no polling; with automatic uploads off, it checks once on startup.

## Settings

| Setting | Default |
| --- | --- |
| Upload automatically | On |
| Include hidden games | Off |
| PC name (shown on the website) | The Windows computer name |
| Exclude games with tag/genre "visual novel" | Off |
| Get Play next marks from the web library | On |
| Ask to install games marked to play next | On |

The server is fixed at build time: `WebConfig.ServerUrl` in [`WebConfig.cs`](PlayniteLibraryExporter/WebConfig.cs). It points at https://www.myplaynitelibrary.com; if the site moves again, change it there and release a new version. Linked PCs keep working, since their tokens belong to the account rather than the domain.

## Install

Download the `.pext` from the [latest release](https://github.com/vishwanatharondekar/playnite-export-to-web/releases/latest), close Playnite, and double-click it.

To install a build of your own instead, either:

- Pack it with `Toolbox.exe pack` and double-click the `.pext` file, or
- Copy `PlayniteLibraryExporter\bin\Release\*` into `%AppData%\Playnite\Extensions\PlayniteLibraryWeb_6470f7f6-0f8e-4f44-a3f9-86c1cc82028f` (for a portable Playnite, `Playnite\Extensions\…` next to `Playnite.DesktopApp.exe`), so that `extension.yaml` and `PlayniteLibraryWeb.dll` sit directly inside that folder.

Export Library to Web has its own add-on id, so it can be installed next to Playnite Library Exporter.

## Developer build

A .NET Framework 4.6.2 WPF project; it builds on Windows only. It references the Playnite SDK at `Playnite\Playnite.SDK.dll` in the repository root (a portable Playnite copy, git-ignored).

```powershell
& 'C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\MSBuild\Current\Bin\amd64\MSBuild.exe' `
  'PlayniteLibraryExporter\PlayniteLibraryExporter.sln' `
  /t:Build `
  /p:Configuration=Release

.\scripts\Install-Portable.ps1 -Configuration Release   # copy into the portable Playnite
.\Playnite\Toolbox.exe pack .\PlayniteLibraryExporter\bin\Release .\dist
```

## Releasing

Every push to `main` is released automatically by the **Build** workflow:

1. The version is the major.minor from `PlayniteLibraryExporter/extension.yaml` plus the workflow run number (e.g. `1.0.7`); it is stamped into the build, not committed. Bump major or minor in `extension.yaml` for bigger releases.
2. The `.pext` is published as GitHub release `v<version>`, with the commit subjects since the previous release as notes.
3. The version is added to `installer.yaml` in a `github-actions[bot]` commit, which does not trigger another build.

Pull requests and manual runs only build and upload the `.pext` as a workflow artifact.

`installer.yaml` is the manifest for Playnite's add-on update system; register this URL in the Playnite add-on database:

```text
https://raw.githubusercontent.com/vishwanatharondekar/playnite-export-to-web/main/installer.yaml
```

## Troubleshooting

- **Linking says the code expired:** codes last 10 minutes. Start again from the settings.
- **"This PC was unlinked":** the PC was unlinked from the website. Link again.
- **Uploads fail:** check `Extensions -> Export Library to Web` errors in Playnite's notifications and `extensions.log` in the Playnite folder.
- **Plugin does not appear:** confirm `extension.yaml` and `PlayniteLibraryWeb.dll` are directly inside the extension folder.

## Examples

See `examples\playnite-library.example.json` for the upload format.

## Playnite add-on browser

[`addon-database/`](addon-database) holds the manifest for Playnite's add-on database. Submissions are on hold
until the new add-on portal opens (planned for the end of 2026); submit it then.
