# Stremio keeps loading while the torrent downloads

If a video in **Stremio Enhanced** downloads quickly but sits on the loading screen, the app may be fetching parts of the file it won't need until later. These fixes help it get the parts needed to start watching sooner. Startup still depends on which parts other people are sharing.

## Which download do I need?

**Start with the JavaScript patch** if Stremio Enhanced runs `server.js` directly. See the [Linux instructions](#linux) or [Windows instructions](#windows). The patch also fixes a playback error with FFmpeg 9. [JavaScript patch release](https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/tag/v4.25.2-serverjs.1)

**Choose libtorrent** if you're on 64-bit Linux and want to try a separate streaming server. It runs alongside Stremio and handles torrent downloads for it. [Linux binary release](https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/tag/v0.1.8-playback.1)

Use one option at a time.

## Install the JavaScript patch

The patch applies to **streaming server version 4.25.2**. The Stremio Enhanced app has its own version number.

### Linux

1. Open Stremio Enhanced once to finish setting it up, then quit it completely. If it's still in the system tray, choose **Quit** there.
2. Open Terminal and paste the block below. It downloads the official 4.25.2 server and checks its checksum before applying the patch. It then backs up your current server files and installs the patched copy. It requires `curl`, `patch`, and `sha256sum`.
3. If Terminal prints **Installed patched server 4.25.2**, reopen Stremio Enhanced normally and try the same stream again.

```bash
(
  set -eu
  server_dir="${XDG_CONFIG_HOME:-$HOME/.config}/stremio-enhanced/streamingserver"
  if [ ! -f "$server_dir/server.js" ]; then
    printf '%s\n' "No server.js found in $server_dir. Set up Stremio Enhanced's streaming server first." >&2
    exit 1
  fi

  work_dir=$(mktemp -d)
  trap 'rm -f -- "$work_dir/server.js" "$work_dir/server.patch" "$work_dir/version.txt"; rmdir -- "$work_dir"' EXIT
  cd "$work_dir"
  curl -fL https://dl.strem.io/server/v4.25.2/desktop/server.js -o server.js
  curl -fL https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/download/v4.25.2-serverjs.1/server-js-4.25.2.patch -o server.patch
  printf '%s\n' '325d8c9c570394f233e34863ace6ef85c52cbe077cda4e762141e6c8b7325bdc  server.js' | sha256sum -c -
  patch --batch --forward --fuzz=0 -p1 < server.patch

  backup_dir=$(mktemp -d "$server_dir/backup-before-4.25.2.XXXXXX")
  cp -- "$server_dir/server.js" "$backup_dir/"
  if [ -f "$server_dir/version.txt" ]; then
    cp -- "$server_dir/version.txt" "$backup_dir/"
  fi
  printf '%s\n' 'v4.25.2' > version.txt
  cp -- server.js version.txt "$server_dir/"
  printf 'Installed patched server 4.25.2.\nBackup: %s\n' "$backup_dir"
)
```

**Undo it:** Quit Stremio again. Open the backup folder printed in Terminal and copy its files back into the parent `streamingserver` folder, replacing the patched files. If the backup has no `version.txt`, remove the `version.txt` added by the patch. Reopen Stremio. If Stremio offers a newer streaming server, installing it can replace the patch.

### Windows

Stremio Enhanced on Windows can use either Stremio Service or run `server.js` directly. If Enhanced asks which to use, choose **No, use server.js directly** for this patch. If Stremio Service is running in the system tray, quit it before starting the local server. [Stremio Enhanced's Windows startup code](https://github.com/REVENGE977/stremio-enhanced/blob/main/src/main.ts)

Open **Settings > Streaming Server > Open Server Folder** in Stremio Enhanced, or paste this into File Explorer's address bar:

```text
%APPDATA%\stremio-enhanced\streamingserver
```

That's where Enhanced looks for `server.js` and `version.txt`. These steps apply to Enhanced's direct mode. The official Stremio app has its own install layout, and Stremio Service runs its own copy of `server.js`. [Enhanced's folder settings](https://github.com/REVENGE977/stremio-enhanced/blob/main/src/core/Properties.ts), [Stremio Service startup code](https://github.com/Stremio/stremio-service/blob/master/src/server.rs)

1. Quit Stremio Enhanced completely. In the server folder, copy your existing `server.js` and `version.txt`, if present, somewhere safe.
2. Open **Git Bash** from [Git for Windows](https://gitforwindows.org/) and paste the block below. It downloads the official bundle and produces a patched `server.js` and a matching `version.txt` in a temporary folder.
3. Copy those two files from the folder that opens in File Explorer into the server folder above. If Explorer doesn't open, paste the path printed in Git Bash into Explorer's address bar. Reopen Enhanced. If it still has Stremio Service saved as its startup choice, stop the Service and use **Settings > Streaming Server > Start Server** or **Reload Server**.

```bash
(
  set -eu
  work_dir=$(mktemp -d)
  cd "$work_dir"
  curl -fL https://dl.strem.io/server/v4.25.2/desktop/server.js -o server.js
  curl -fL https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/download/v4.25.2-serverjs.1/server-js-4.25.2.patch -o server.patch
  printf '%s\n' '325d8c9c570394f233e34863ace6ef85c52cbe077cda4e762141e6c8b7325bdc  server.js' | sha256sum -c -
  git -c apply.ignoreWhitespace=no apply --whitespace=nowarn server.patch
  printf '%s\n' 'v4.25.2' > version.txt
  windows_path=$(cygpath -w "$work_dir")
  printf 'Patched files: %s\n' "$windows_path"
  explorer.exe "$windows_path" || true
)
```

**Undo it:** Quit Enhanced, restore the original files from your backup, and reopen the app. If either file was absent before, remove the corresponding file you added.

## Try the separate libtorrent server

1. Download [`stream-server-linux-x86_64-libtorrent-2.1`](https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/download/v0.1.8-playback.1/stream-server-linux-x86_64-libtorrent-2.1). It needs 64-bit Intel or AMD Linux, the system library `libtorrent-rasterbar.so.2.1`, FFmpeg, and FFprobe.
2. Quit Stremio and stop any other streaming server you have running. Open Terminal in the folder with the downloaded file and run:

   ```bash
   chmod +x stream-server-linux-x86_64-libtorrent-2.1
   STREAM_SERVER_HTTP_PORT=11470 STREAM_SERVER_DISABLE_HTTPS=1 \
     ./stream-server-linux-x86_64-libtorrent-2.1 --no-tray
   ```

3. Keep that Terminal open. In a second Terminal, start Stremio Enhanced with `--no-stremio-server` so it uses the server you just started. For an AppImage, open Terminal in its folder and run `./Stremio.Enhanced.AppImage --no-stremio-server`, using your AppImage's actual filename.

**Switch back:** Quit Stremio, press **Ctrl+C** in the server's Terminal, and reopen Stremio from its regular app shortcut.

The [libtorrent source and build instructions](https://github.com/Minnona/stremio-libtorrent-playback-fix/tree/libtorrent-source#build-from-source) include newer changes such as opening videos in MPV with your own MPV settings. The downloadable binary is an earlier build.

## Credits

The libtorrent backend is based on [Stream Server](https://github.com/stremio-native/stream-server) by perpetus and contributors. See the [MIT license](LICENSE).
