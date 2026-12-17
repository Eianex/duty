<p align="center">
  <img src="img/duty_logo.png" alt="DUTY logo" width="160">
</p>

<h3 align="center">Download & Upload To YouTube</h3>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11.9%20bundled-3776AB?logo=python&logoColor=white" alt="Bundled Python 3.11.9">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6" alt="Windows 10/11">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license">
</p>

DUTY is a small Windows app that does three things: it **downloads** YouTube
videos (as MP4 or MP3), **uploads** your own videos to your channel, and
**converts** MP4 files you already have into MP3s.

You can use it through a simple desktop window, or automate it from the command
line if you'd rather script things. There are no API keys to set up and no
third-party services involved. It signs in to YouTube through a real Firefox
window, just like you would.

<p align="center">
  <img src="img/gui-window.png" alt="The DUTY window, open on the Download tab" width="560">
</p>

## Getting started

DUTY comes with its own Python 3.11.9 x64, Python libraries, Firefox,
GeckoDriver, FFmpeg, Deno and provider dependencies. You don't need to install
Python, pip or any other tool, and there is no installation setup.
Use Windows 10 or 11 x64 and extract the complete folder somewhere writable.

1. Download the code: **Code → Download ZIP** on GitHub (then extract it), or
   clone it:

   ```bash
   git clone https://github.com/Eianex/duty.git
   ```

2. Download the bundled Windows tools,
   [`duty-windows-runtime.zip`](https://github.com/Eianex/duty/releases/download/runtime-windows-2026-12-17-linux-arm64/duty-windows-runtime.zip) (about 540 MB, from
   [this release](https://github.com/Eianex/duty/releases/tag/runtime-windows-2026-12-17-linux-arm64)), and extract it **into the DUTY folder**, the one
   that contains `DUTY.exe`. Afterwards `local/runtime/` and
   `local/provider/server/` must be inside that folder.

3. Double-click **`DUTY.exe`**. It checks the bundled files locally and opens
   the app. No terminal or installation window is needed.

4. The first time you download or upload, DUTY opens Firefox and asks you to sign
   in to Google. Complete any verification prompts and select your channel.
   DUTY saves that session. Local MP4-to-MP3 conversion needs no login or internet.

The complete extracted download is approximately 1.5 GB. Keep the entire folder
together when moving it. Updates include the required tools; DUTY doesn't
download or silently upgrade its dependencies. Your saved login and history are
separate from those bundled files.

<details>
<summary>If DUTY reports missing or incomplete files</summary>

Download [`duty-windows-runtime.zip`](https://github.com/Eianex/duty/releases/download/runtime-windows-2026-12-17-linux-arm64/duty-windows-runtime.zip) again and extract it into the
DUTY folder, replacing existing files. There is no `setup` command or automatic
installation fallback.

For repository maintainers: the bundled tools are not stored in Git. They are
published as the `duty-windows-runtime.zip` asset of a GitHub Release, and
release downloads do not use Git LFS bandwidth. When the bundle changes, publish a
new release with an updated ZIP and keep `vendor/bundle-manifest.json` in step.

</details>

## Running on Linux (including ARM64)

The bundled runtime is Windows x64 only. On Linux, DUTY uses the same pinned
versions installed for your machine under `local/runtime/linux/` and
`local/provider/server-linux/`. Both are ignored by Git, and the Windows bundle
stays untouched. Tested on Ubuntu 24.04 aarch64 (Oracle Ampere A1).

You need `git`, `curl`, `unzip`, `xz-utils`, Node.js 22 + npm,
[uv](https://docs.astral.sh/uv/) and FFmpeg (`sudo apt install ffmpeg`). Then,
from an empty folder:

```bash
# The Windows tools live in a release ZIP, not in Git, so the clone is small:
git clone https://github.com/Eianex/duty.git
cd duty

ARCH=$(uname -m)   # aarch64 or x86_64
L=local/runtime/linux; mkdir -p $L/geckodriver $L/deno
curl -fL https://archive.mozilla.org/pub/firefox/releases/152.0.5/linux-$ARCH/en-US/firefox-152.0.5.tar.xz | tar -xJ -C $L
curl -fL https://github.com/mozilla/geckodriver/releases/download/v0.37.1/geckodriver-v0.37.1-linux$([ $ARCH = aarch64 ] && echo -aarch64 || echo 64).tar.gz | tar -xz -C $L/geckodriver
curl -fLo /tmp/deno.zip https://github.com/denoland/deno/releases/download/v2.8.3/deno-$ARCH-unknown-linux-gnu.zip && unzip -o /tmp/deno.zip -d $L/deno

uv venv --python 3.11 $L/venv
VIRTUAL_ENV=$PWD/$L/venv uv pip install -r requirements.txt

cp -r vendor/bgutil/server local/provider/server-linux
(cd local/provider/server-linux && npm ci --omit=dev)

python3 src/main.py status --check   # should print: Linux runtime ready
```

Use `python3 src/main.py ...` for every command in this README. DUTY switches
to its own environment on its own. Run the window with `python3 src/gui.py`.
The window (PySide6) also needs Qt's system libraries on a minimal server:
`sudo apt install libegl1 libgl1 libxkbcommon0 libxkbcommon-x11-0 libxcb-cursor0 libdbus-1-3`.

- **Login** opens a normal Firefox window, so it needs a desktop session
  (`DISPLAY`). On a server, run it inside a VNC desktop.
- **Uploads** run Firefox headless automatically when there's no display.
  Downloads and conversions don't need a display.
- **Ubuntu 23.10+** restricts the user namespaces Firefox uses for its sandbox
  (`unshare(CLONE_NEWPID): EPERM` in the log). DUTY still works. To restore
  the full sandbox, add an AppArmor profile for DUTY's Firefox like
  Ubuntu's own `/etc/apparmor.d/firefox`:

  ```bash
  F=$PWD/local/runtime/linux/firefox
  sudo tee /etc/apparmor.d/duty-firefox >/dev/null <<EOF
  abi <abi/4.0>,
  include <tunables/global>
  profile duty-firefox $F/{firefox,firefox-bin,glxtest,vaapitest} flags=(unconfined) {
    userns,
  }
  EOF
  sudo apparmor_parser -r /etc/apparmor.d/duty-firefox
  ```

## Using the app

The window has three tabs. Only one job runs at a time, and you can cancel it
from the button below the form.

### Download

Paste a YouTube link, pick where to save it, and choose a format.
**MP4** gets the best video and audio YouTube has, without re-encoding. **MP3**
grabs the best audio and turns it into an MP3. If you need an exact resolution,
open **Optional quality settings** and pick 1080p or 4K. The download fails
instead of quietly giving you something smaller.

<p align="center">
  <img src="img/gui-download.png" alt="MP4 and MP3 format buttons" width="520">
</p>

By default, files go to `local/downloads/`. If a download gets interrupted, running
it again with the same options picks up where it left off.

### Upload

Pick an MP4 or MKV, give it a title (or leave it empty to use the filename), a
description, a visibility and an audience. Uploads are **public** and **not made
for kids** unless you change them, and the window always tells you which
visibility you're about to use.

<p align="center">
  <img src="img/gui-upload.png" alt="Upload form with title, description, visibility and audience" width="520">
</p>

### Convert

Choose an MP4 on your computer and DUTY saves an MP3 next to it with the same
name. Your original file isn't changed, and an existing MP3 is never replaced.
This works offline and doesn't need a YouTube login.

<p align="center">
  <img src="img/gui-convert.png" alt="Convert tab with an MP4 file picker" width="520">
</p>

### The status panel

At the bottom, DUTY checks its tools and your saved login when it starts. A green
✓ means the check passed, ○ means it's still checking or needs your attention,
and ✕ means something failed. **Refresh login** reopens Firefox if you ever
need to sign in again.

<p align="center">
  <img src="img/gui-status.png" alt="Status panel listing installed tools and connection checks" width="520">
</p>

A green panel means the local checks passed. It can't promise YouTube won't throw a
bot check at you later.

## Using the command line

Everything the window does is also available as a command, which is handy for
scripts, scheduled tasks or other tools.

| What you want | Command |
|---|---|
| Sign in (or refresh the login) | `local/runtime/python/python.exe src/main.py login` / `login --refresh` |
| Check that everything is ready | `local/runtime/python/python.exe src/main.py status` |
| Download a video | `local/runtime/python/python.exe src/main.py download "URL"` |
| Download audio only | `local/runtime/python/python.exe src/main.py download "URL" --format mp3` |
| Convert an MP4 to MP3 | `local/runtime/python/python.exe src/main.py convert "clip.mp4"` |
| Upload a video | `local/runtime/python/python.exe src/main.py upload "clip.mp4" --title "My video"` |
| See past transfers | `local/runtime/python/python.exe src/main.py history` |

A few more options:

```bash
local/runtime/python/python.exe src/main.py download "URL" --output "D:\Videos" --exact-1080
local/runtime/python/python.exe src/main.py download "URL" --exact-4k
local/runtime/python/python.exe src/main.py convert "clip.mp4" --overwrite
local/runtime/python/python.exe src/main.py upload "clip.mkv" --visibility private --description "Behind the scenes"
local/runtime/python/python.exe src/main.py status --online
```

Run `local/runtime/python/python.exe src/main.py --help` (or `--help` after any command) to see everything.

### Upload details from a file

Instead of passing the title and description on the command line, you can put a
`metadata.json` next to the video (or point to one with `--metadata PATH`):

```json
{"title": "My video", "description": "", "visibility": "public", "made_for_kids": false}
```

Command-line options win over the file, and the file wins over `settings.toml`.
Use `--made-for-kids` / `--no-made-for-kids` to set the audience, and
`--headless` to hide the upload browser. The login window is always visible.

### Automating it

Add `--json` for machine-readable output and `--non-interactive` so DUTY never
pops up a login window in the middle of a script:

```bash
local/runtime/python/python.exe src/main.py --json --non-interactive download "URL"
```

The JSON result goes to stdout and progress goes to stderr. Exit codes are
`0` success, `1` failure (or an upload that couldn't be confirmed), `2` login
needed and `130` cancelled.

## Using it from Python

If you'd rather call DUTY from your own script, put the script in the project
folder (or add the folder to your import path), run it with
`local/runtime/python/python.exe your_script.py`, and use the same helpers the app uses:

```python
from src.core import Config
from src.download import download_video, convert_video
from src.upload import upload_video

config = Config()
config.non_interactive = True

result = download_video("https://www.youtube.com/watch?v=VIDEO_ID", config=config)
print(result.to_dict())

# convert_video("clip.mp4", config=config)
# upload_video("clip.mkv", config=config, title="My video", visibility="private")
```

`config.on_event` receives progress updates, and `config.cancel_event.set()`
asks the current job to stop.

## Where your stuff lives

- **`settings.toml`** has the upload defaults (visibility, audience, headless)
  and a few timeouts. It's the only config file.
- **`local/runtime/`** and **`local/provider/server/`** contain the bundled tools
  and libraries. These public dependency files are included in Git.
- Other **`local/`** folders hold your saved login, cookies, downloads, history
  and working caches. These private and generated files stay ignored by Git.

You can move the whole folder somewhere else and it keeps working. Don't share
your `local/` folder with anyone, though, because it's signed in to your account.
If you manage more than one channel, use a separate copy of DUTY for each.

## If an upload gets stuck

Occasionally YouTube Studio doesn't clearly confirm that an upload finished.
When that happens, DUTY marks the upload as *unresolved* and refuses to upload
the same file again, so you never end up with a duplicate video. It also happens
if you cancel or close the window after the file has started uploading.

Check your channel in YouTube Studio, then tell DUTY what happened:

```bash
local/runtime/python/python.exe src/main.py history --resolve upload_JOB_ID --status completed --video-id VIDEO_ID
```

If you're sure no video was created, use `--status failed` instead. That lets you
try the upload again.

## What it doesn't do (yet)

DUTY handles one video at a time. It doesn't do playlists, batches, search,
scheduled uploads, thumbnails, tags, playlist management or editing videos that
are already on your channel.

> **Heads-up:** If something looks off, please open an issue.

## Credits & licenses

DUTY's own code is [MIT licensed](LICENSE). It stands on the shoulders of
[yt-dlp](https://github.com/yt-dlp/yt-dlp), FFmpeg, Firefox, GeckoDriver, Deno,
PySide6 and the [BgUtils PO-token provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider),
which keep their own licenses (BgUtils is GPL-3.0). See
[THIRD_PARTY.md](THIRD_PARTY.md) for the full details.

Working on the code? [AGENTS.md](AGENTS.md) and
[`.agents/docs/project.md`](.agents/docs/project.md) explain how the project is put together.
