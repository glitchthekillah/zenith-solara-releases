<p align="center"><img src="docs/images/logo.png" width="110" alt=""></p>

# Zenith Solara

Solara is a media server and a set of apps for watching, listening and reading from it. The apps also play from Jellyfin, Kavita and Emby servers, request through Umbra or Seerr, and keep everything signed in through your Zenith account.

<p align="center"><img src="docs/images/home.jpg" alt="Solara's home screen, with the sun above a featured film" width="100%"></p>

<p align="center"><img src="docs/images/movies.jpg" alt="The movie library" width="49%"> <img src="docs/images/title.jpg" alt="A title page" width="49%"></p>

Get the newest version from **[Releases](https://github.com/glitchthekillah/zenith-solara-releases/releases/latest)**. Once installed, the apps update themselves.

## Which file do I need?

| Device | File |
| --- | --- |
| Windows | `Solara-…-windows-setup.exe` (installs Solara). The `-windows.zip` runs without installing. |
| Android phone or tablet | `Solara-…-android.apk` |
| Android TV, Google TV, Fire TV | `Solara-…-android.apk` (the same file; see below) |
| Linux | `-x86_64.AppImage` works on almost any distro. Debian and Ubuntu can use the `.deb`, Fedora and openSUSE the `.rpm`. |
| Mac | `-macos.zip` |
| Your own server | The Solara server runs in Docker. See *Running the server* below. |

## Installing

**Windows.** Run the setup file. If Windows SmartScreen shows "Windows protected your PC", choose *More info*, then *Run anyway*.

**Android.** Open the `.apk` on your phone. If it asks, allow your browser or file app to install apps, then tap *Install*.

**Linux.** AppImage: make it runnable (right-click, Properties, *Allow executing*) and open it. Or install the `.deb` or `.rpm` with your software installer.

**Mac.** Unzip, then drag Solara into Applications. The first time, right-click it and choose *Open*.

## Installing on a TV

TVs don't have a normal web browser, so Solara goes on with a small free app called **Downloader**.

1. On the TV, open the Play Store (or the Amazon Appstore on a Fire TV), search for **Downloader** by AFTVnews, and install it.
2. Let Downloader install apps: on Android TV and Google TV, *Settings, Apps, Security and restrictions, Unknown sources*, then turn on Downloader. On a Fire TV, *Settings, My Fire TV, Developer options, Install unknown apps*, then turn on Downloader.
3. Open Downloader, type **zenithapp.dev/tv** in the address box and press *Go*. It always fetches the newest Solara.
4. Choose *Install* when asked. Solara appears with your other apps, and updates itself from then on.

Sign in with your Zenith account on the TV (it shows a code you approve from your phone), and every server you've saved to your account is there.

## Running the server

The server is a Docker image, `ghcr.io/glitchthekillah/zenith-solara`. A ready compose file is on [solara.zenithapp.dev](https://solara.zenithapp.dev/#host).

To update it, run `docker compose pull`, then `docker compose up -d`. The admin page tells you when a new version is out.

**One-click updates are optional.** They need the Docker socket, which gives Solara control of Docker on your machine, so they're off until you switch them on. Add this under `volumes` and run `docker compose up -d`:

```yaml
      - /var/run/docker.sock:/var/run/docker.sock
```

Solara then updates from its admin page with one click, and goes back to the old version if the new one doesn't start.

## About

## Credits

Created by glitch: idea, features, design direction and technical direction, including choosing Flutter over Tauri for the apps. Code written with Claude, an AI by Anthropic.

Pictures: demo library. Films and stills from the Blender Foundation open movies, CC BY (studio.blender.org), cropped and regraded: Sintel, Charge, Singularity, Tears of Steel, Coffee Run, Wing It!, Big Buck Bunny. Other titles are made up. The sun: courtesy of NASA/SDO and the AIA, EVE, and HMI science teams. NASA does not endorse Solara.

Solara is written from scratch. Copyright glitchthekillah. All rights reserved; the source code is not published here.
