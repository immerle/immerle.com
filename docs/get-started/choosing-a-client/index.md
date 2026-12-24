# Choosing a client

Source: https://immerle.com/docs/get-started/choosing-a-client/

The server from [Quick Start](https://immerle.com/docs/get-started/quick-start/) is running, now pick how you
want to listen. See [Compare clients](https://immerle.com/docs/clients/compare/) for the full
feature/platform breakdown.

## Immerle app (recommended)

**Web** needs nothing, it's already at `http://<host>:4533`. For everything
else, grab the installer for your platform from the
[latest release](https://github.com/immerle/immerle/releases/latest):

**macOS**

```bash
# Apple Silicon
curl -L -o Immerle.dmg https://github.com/immerle/immerle/releases/latest/download/Immerle-mac-arm64.dmg && open Immerle.dmg
# Intel
curl -L -o Immerle.dmg https://github.com/immerle/immerle/releases/latest/download/Immerle-mac-x64.dmg && open Immerle.dmg
```

**Windows**

Download
[Immerle-win-x64.exe](https://github.com/immerle/immerle/releases/latest/download/Immerle-win-x64.exe)
and run it.

**Linux**

```bash
# Debian/Ubuntu
curl -L -o immerle.deb https://github.com/immerle/immerle/releases/latest/download/Immerle-linux-amd64.deb && sudo apt install ./immerle.deb
# Any distro (AppImage)
curl -L -o Immerle.AppImage https://github.com/immerle/immerle/releases/latest/download/Immerle-linux-x86_64.AppImage && chmod +x Immerle.AppImage && ./Immerle.AppImage
```

**iOS**

Not published to an app store yet, build it yourself, see
[Connecting clients](https://immerle.com/docs/clients/#the-immerle-app-recommended).

**Android**

Not on the Play Store yet: download
[immerle.apk](https://github.com/immerle/immerle/releases/latest/download/immerle.apk)
on your phone and install it (you'll need to allow installs from your browser
or file manager).

It's capability-aware and syncs playback across devices, see
[Connecting clients](https://immerle.com/docs/clients/#the-immerle-app-recommended) for the
details.

## `iml` (terminal client)

A single small binary, no GUI, barely touches memory or CPU, good for having
music running in the background without competing with a game.

**macOS**

```bash
# Apple Silicon
curl -L https://github.com/immerle/immerle/releases/latest/download/iml-darwin-arm64.tar.gz | tar xz && sudo install -m 0755 iml* /usr/local/bin/iml
# Intel
curl -L https://github.com/immerle/immerle/releases/latest/download/iml-darwin-amd64.tar.gz | tar xz && sudo install -m 0755 iml* /usr/local/bin/iml
```

**Windows**

Download
[iml-windows-amd64.zip](https://github.com/immerle/immerle/releases/latest/download/iml-windows-amd64.zip)
(or the [arm64 build](https://github.com/immerle/immerle/releases/latest/download/iml-windows-arm64.zip)),
extract it, and run `iml.exe` from that folder.

**Linux**

```bash
# amd64
curl -L https://github.com/immerle/immerle/releases/latest/download/iml-linux-amd64.tar.gz | tar xz && sudo install -m 0755 iml* /usr/local/bin/iml
# arm64
curl -L https://github.com/immerle/immerle/releases/latest/download/iml-linux-arm64.tar.gz | tar xz && sudo install -m 0755 iml* /usr/local/bin/iml
```

Run `iml`, enter your server URL and credentials once, they're saved for next
time. See [Connecting clients](https://immerle.com/docs/clients/#iml-terminal-client) for
the keybindings.

## A Subsonic/OpenSubsonic client you already use

Point it at `http://<host>:4533` with your Immerle credentials. Works as a
fallback: browsing, search, streaming, transcoding, playlists, scrobbling,
but none of the Immerle-only features. See
[Connecting clients](https://immerle.com/docs/clients/#subsonic--opensubsonic-clients) for
tested clients (Supersonic, Symfonium, DSub).

## Next

- [The 5 commandments of security](https://immerle.com/docs/get-started/security/): read before you connect
  from outside your home network.
