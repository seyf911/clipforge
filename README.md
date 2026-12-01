# ClipForge

A local AI video clipper. Point it at a long video and it finds the highlights, then cuts them into short vertical clips with captions.

Everything runs on your own machine. Nothing is uploaded to a server.

## Download

Grab `ClipForge.exe` from the [latest release](https://github.com/seyf911/clipforge/releases/latest).

## Install from a terminal

Paste this into PowerShell:

```powershell
$d="$env:LOCALAPPDATA\ClipForge"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest -Uri "https://github.com/seyf911/clipforge/releases/download/v1.0.0/ClipForge.exe" -OutFile "$d\ClipForge.exe"; Start-Process "$d\ClipForge.exe"
```

It downloads the app, then starts it. The app runs a local server on `127.0.0.1:8765` and opens your browser. The first launch takes 10-15 seconds while Windows unpacks the single-file executable.

Windows may show "Windows protected your PC" because the app is unsigned. Click **More info**, then **Run anyway**.

## Usage

1. Open the app in your browser.
2. Drop a video file on the page, or paste a YouTube link.
3. Set how many clips you want and how long they should be.
4. Click **Make clips**.

Results appear below with a preview of each clip. Download the ones you want.

## Requirements

Windows 10 or 11. Everything else is bundled.

## Notes

- Captions need a speech model that downloads on first use.
- The app listens on localhost only, so it is not reachable from other machines.
- Intended for your own content. Respect the platform terms of service for wherever you publish.
