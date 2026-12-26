# Stremio playback fixes

Two streaming backend options for Stremio Enhanced on Linux. Both prioritize the data needed to start playback when a torrent is already downloading.

- **JavaScript fallback** - Patch the built-in `server.js` if you use Stremio Enhanced’s default streaming server. [Download the 4.25.2 patch](https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/tag/v4.25.2-serverjs.1).
- **libtorrent backend** - Run a separate Rust streaming server with playback-first scheduling. [Download the Linux x86-64 build](https://github.com/Minnona/stremio-libtorrent-playback-fix/releases/tag/v0.1.8-playback.1) or [browse the source and build instructions](https://github.com/Minnona/stremio-libtorrent-playback-fix/tree/libtorrent-source#build-from-source).

## Install the JavaScript patch

The patch is for the official **4.25.2** bundle. It updates the FFmpeg 9 transcode flag, queues HLS requests during seeks, keeps recent segments cached, and tunes torrent read-ahead and peer requests.

Clone this repo and run the following from its root:

```bash
curl -fL https://dl.strem.io/server/v4.25.2/desktop/server.js -o server.js &&
  printf '%s\n' '325d8c9c570394f233e34863ace6ef85c52cbe077cda4e762141e6c8b7325bdc  server.js' | sha256sum -c - &&
  patch --fuzz=0 -p1 < patches/server-js-4.25.2.patch &&
  node --check server.js
```

Quit Stremio Enhanced and back up your existing `server.js` and `version.txt`. Copy the patched file to `${XDG_CONFIG_HOME:-$HOME/.config}/stremio-enhanced/streamingserver/` and set `version.txt` in that directory to `v4.25.2`. Start Stremio Enhanced normally. Keep the backup so you can restore both files if needed.

## Run the libtorrent backend

The release build needs x86-64 Linux, `libtorrent-rasterbar.so.2.1`, FFmpeg, and FFprobe. Download the asset named `stream-server-linux-x86_64-libtorrent-2.1` from the linked release. Stop any streaming server using port 11470, then run:

```bash
chmod +x stream-server-linux-x86_64-libtorrent-2.1
STREAM_SERVER_HTTP_PORT=11470 STREAM_SERVER_DISABLE_HTTPS=1 \
  ./stream-server-linux-x86_64-libtorrent-2.1 --no-tray
```

Start Stremio Enhanced with `--no-stremio-server` to use the replacement server at `http://127.0.0.1:11470`. For the MPV integration and subsequent fixes, build from the [libtorrent source branch](https://github.com/Minnona/stremio-libtorrent-playback-fix/tree/libtorrent-source#build-from-source).

## Credits

The libtorrent backend is based on [Stream Server](https://github.com/stremio-native/stream-server), by perpetus and contributors. See the [MIT license](LICENSE). The JavaScript patch applies to Stremio’s separately distributed server bundle.
