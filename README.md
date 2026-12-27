# YouTubeVideoDownload
YouTube Video Download Application

**Notice**

Only download videos that you have permission to download

**Instructions for use**
# YouTubeVideoDownload
YouTube Video Download Application

## Notice
Only download videos that you have permission to download.

## Instructions for Use
1. Download the zipped folder.
2. Unzip the contents.
3. Run the app (`py app.py` after installing dependencies from `requirements.txt`, or double-click `start.bat` if you add one).
4. In the top box, enter your YouTube links.
   - **Warning:** If entering multiple links, separate them with commas or new lines (Enter).
5. Click **Download** and wait for the batch to finish.
   - **Note:** The progress bar, activity log, and recent history table update as downloads run and complete.
6. To view downloaded files, click **Open YTvideos Folder** under the URL input box.

## Components
- **Desktop GUI & Threading (`app.py`)**
  - Builds the `tkinter` interface (URL text area, action buttons, progress bar, activity log, and history table).
  - Runs downloads inside a `ThreadPoolExecutor` worker so the UI stays responsive, passing status/progress updates back through a `queue.Queue` polled by `root.after()`.
  - Hooks into File Explorer (`os.startfile`) to open the output folder.
- **Download & Dependency Engine (`YouTubeDownload.py`)**
  - Runtime bootstrapping: `load_yt_dlp()` checks for/installs `yt-dlp`, refreshes site-packages, and guards against `debugpy` restart loops.
  - Media tooling: `ensure_ffmpeg()` and `_refresh_ffmpeg_path()` locate `ffmpeg`, attempt a Windows `winget` install when missing, and pass `ffmpeg_location` to `yt-dlp` (with a single-stream MP4 fallback).
  - Download execution & hooks: `link_download()` and `make_progress_hook()` configure `yt-dlp` options, merge streams to MP4 when possible, and format CLI progress bars.
- **URL Validation & Normalization (`validators.py`)**
  - `normalize_url()` trims input and prepends `https://` for bare YouTube/short-link domains.
  - `is_valid_youtube_url()` checks scheme, allowed hostnames, and paths (`/watch` with `v=`, `/shorts/`, `/live/`, `/embed/`, or `youtu.be/<id>`).
- **Persistence Layer (`db.py`)**
  - `HistoryDB` wraps SQLite (`history.db`) to record completed/failed downloads, errors, and UTC timestamps, and to query recent history.
- **Storage & Packaging (`YTvideos/`, `requirements.txt`)**
  - `YTvideos/` stores downloaded media files, and `requirements.txt` pins the Python dependency (`yt-dlp`).

## Software Required
- **Python 3** (includes built-in `tkinter` and `sqlite3` on standard Windows installs)
- **`yt-dlp`** (installed via `requirements.txt` or bootstrapped at runtime)
- **FFmpeg** (detected on `PATH` or installed via `winget` on Windows)
- **Windows OS tools:** File Explorer
1.) Download zipped folder 

2.) Unzip the contents

3.) Double click start to download required software and start the application

4.) In the top box enter your links

**Warning** If there are multiple links ensure that you press enter between each, or add commas

5.) After all links are added press the download button and wait for the videos to download

**Note** There is a status bar, activity log, and recent history boxes that will indicate if the download was completed, when the video is ready

6.) To view the video click the OpenYTvideos Folder located under the box that the URLs were enterd


# Components
**Desktop GUI & Threading (app.py)**

- Builds the tkinter interface (URL text area, action buttons, progress bar, activity log, and history table).

- Runs downloads inside a ThreadPoolExecutor worker so the UI stays responsive, passing status/progress updates back through a queue.Queue polled by root.after().

- Hooks into Explorer (os.startfile) to open the output folder.

**Download & Dependency Engine (YouTubeDownload.py)**

- Runtime bootstrapping: load_yt_dlp() checks for/installs yt-dlp, refreshes site-packages, and guards against debugpy restart loops.

- Media tooling: ensure_ffmpeg() and _refresh_ffmpeg_path() locate ffmpeg, attempt a Windows winget install when missing, and pass ffmpeg_location to yt-dlp (with a single-stream MP4 fallback).

- Download execution & hooks: link_download() and make_progress_hook() configure yt-dlp options, merge streams to MP4 when possible, and format CLI progress bars.

**URL Validation & Normalization (validators.py)**

- normalize_url() trims input and prepends https:// for bare YouTube/short-link domains.

- is_valid_youtube_url() checks scheme, allowed hostnames, and paths (/watch with v=, /shorts/, /live/, /embed/, or youtu.be/<id>).

- Persistence Layer (db.py)

- HistoryDB wraps SQLite (history.db) to record completed/failed downloads, errors, and UTC timestamps, and to query recent history.

- Storage & Packaging (YTvideos/, requirements.txt)

- YTvideos/ stores downloaded media files, and requirements.txt pins the Python dependency (yt-dlp).

**Software Required**

- Python 3
- yt-dlp
- FFmpeg
- Tkinter
- SQLite
- Windows OS tools: File Explorer

