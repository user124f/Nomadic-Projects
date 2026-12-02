# FastProxy CLI

A lightweight Python command-line utility that batch-generates 720p H.264 editing proxies from high-bitrate camera footage using FFmpeg.

## Features
- Automatically scans a target folder for `.mp4` and `.mov` files.
- Generates smooth 720p proxies (`-crf 23`, `-preset veryfast`) inside a `/proxies` subfolder.
- Preserves original audio streams and filenames for easy relinking in NLEs like Adobe Premiere Pro.

## Requirements
- Python 3.8+
- [FFmpeg](https://ffmpeg.org/) installed and added to your system PATH.

## Usage
```bash
python proxy_gen.py /path/to/raw/footage
