# ScreenCapture and ScreenCaptureLive

Two small, free Windows tools. Each is a single program file with nothing to install: download it and double-click.

| Tool | What it does | User guide |
|---|---|---|
| **ScreenCapture** | Captures the screen, or a region of it, as a picture | [ScreenCapture User Guide](ScreenCapture%20User%20Guide.pdf) |
| **ScreenCaptureLive** | Records the screen, or part of it, as an MP4 video | [ScreenCaptureLive User Guide](ScreenCaptureLive%20User%20Guide.pdf) |

| ScreenCapture | ScreenCaptureLive |
|---|---|
| ![ScreenCapture main window](images/main.png) | ![ScreenCaptureLive main window](images/live_main.png) |

## Download

Get the latest version from the **[Releases page](../../releases/latest)**. Download `ScreenCapture.exe`, `ScreenCaptureLive.exe`, or both.

Windows 10 and 11 already include everything the tools need.

> **Note:** GitHub adds "Source code (zip)" and "Source code (tar.gz)" files to every release. They contain only this page's README, license and guides, not the programs' source code. Download the `.exe` files instead.

### Checking your download

Each release includes a `SHA256SUMS.txt` file. To check a download, open PowerShell in the folder with the file and run:

```powershell
Get-FileHash .\ScreenCapture.exe -Algorithm SHA256
```

The hash shown should match the line for that file in `SHA256SUMS.txt`.

### Windows SmartScreen

The programs are not code-signed, so Windows SmartScreen may show "Windows protected your PC" the first time you run one. If you downloaded it from this page, choose **More info**, then **Run anyway**.

## License

ScreenCapture and ScreenCaptureLive are Copyright © 2026 David E. Ellis. They are free to download, install and use for personal use or internal business purposes, on any number of computers. You may share exact, unmodified copies free of charge, but you may not sell them, modify them, or reverse engineer them. Screenshots and recordings you make belong to you. They are provided as is, without warranty.

This is only a summary. The [LICENSE](LICENSE) file has the full terms.
