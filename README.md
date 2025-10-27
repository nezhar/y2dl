# YouTube to MP3 Downloader

A simple bash script that uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://github.com/FFmpeg/FFmpeg) to download videos and extract the audio as MP3 files on Ubuntu/Linux.

## Features

- Downloads videos from YouTube and other supported sites
- Converts videos to high-quality MP3 (192kbps)
- Supports multiple video formats (MP4, MKV, WebM)
- Error handling and dependency checks
- Progress feedback during downloads and conversions

## Installation

### Prerequisites

Install **ffmpeg**:
```bash
sudo apt update
sudo apt install ffmpeg
```

### Install yt-dlp (recommended: use virtual environment)

1. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install yt-dlp:
   ```bash
   pip install -U yt-dlp
   ```

3. The virtual environment needs to be activated whenever you want to run the script:
   ```bash
   source venv/bin/activate
   ./y2dl
   ```

### Alternative: System-wide installation
```bash
pip install --user yt-dlp
# or
sudo apt install yt-dlp  # May be outdated
```

## Usage

1. On first run, the script will create **input.txt** from the example template. You can also create it manually by copying the example:
   ```bash
   cp input.txt.example input.txt
   ```

2. Edit **input.txt** and add video URLs (one per line):
   ```
   https://www.youtube.com/watch?v=example1
   https://www.youtube.com/watch?v=example2
   # Lines starting with # are ignored
   ```

3. Make the script executable (first time only):
   ```bash
   chmod +x y2dl
   ```

4. Run the script:
   ```bash
   ./y2dl
   ```

5. Your MP3 files will be saved in the **output/** directory.

## Notes

- The script automatically creates the `output` and `tmp` directories if they don't exist
- On first run, `input.txt` is automatically created from `input.txt.example`
- Empty lines and lines starting with `#` in input.txt are ignored
- Downloaded videos are stored in the `tmp/` directory and preserved after conversion
- `input.txt`, `output/`, and `tmp/` directories are git-ignored to keep your personal data private
- yt-dlp is the actively maintained fork of youtube-dl with better support and more features
