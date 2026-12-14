# ScreenCapture and ScreenCaptureLive

Two small, free Windows tools, installed together by one setup program.

| Tool | What it does | User guide |
|---|---|---|
| **ScreenCapture** | Captures the screen, or a region of it, as a picture | [ScreenCapture User Guide](ScreenCapture%20User%20Guide.pdf) |
| **ScreenCaptureLive** | Records the screen, or part of it, as an MP4 video | [ScreenCaptureLive User Guide](ScreenCaptureLive%20User%20Guide.pdf) |

| ScreenCapture | ScreenCaptureLive |
|---|---|
| ![ScreenCapture main window](images/main.png) | ![ScreenCaptureLive main window](images/live_main.png) |

## Download and install

1. Get `ScreenCaptureSetup.exe` from the **[latest release](../../releases/latest)**.
2. Run it and accept the license. Tick **Create desktop shortcuts** if you want them.
3. Search for **ScreenCapture** or **ScreenCaptureLive** from the taskbar or Start menu. To keep one on the taskbar, right-click it and choose **Pin to taskbar**.
4. To read a user guide, choose **Help > User Guide (PDF)** in either program, or search for **User Guide** from the Start menu.

It installs for your own user account, so no administrator is needed. Windows 10 and 11 already include everything the tools need.

To uninstall, open **Settings > Apps > Installed apps**, find **ScreenCapture** and choose **Uninstall**. Your captures and recordings are not deleted.

> **Note:** GitHub adds "Source code (zip)" and "Source code (tar.gz)" files to every release. They contain only this page's README, license and guides, not the programs' source code. Download `ScreenCaptureSetup.exe` instead.

### If the installer will not run

Some PCs do not allow setup programs. Download `ScreenCapture-Standalone.zip` from the **[latest release](../../releases/latest)** instead, extract it, and follow [README-Standalone.txt](README-Standalone.txt). The programs run without installing, and the included script can add them to your Start menu. You can also download just `ScreenCapture.exe` or `ScreenCaptureLive.exe`.

### Checking your download

Each release includes a `SHA256SUMS.txt` file. To check a download, open PowerShell in the folder with the file and run:

```powershell
Get-FileHash .\ScreenCaptureSetup.exe -Algorithm SHA256
```

The hash shown should match the one in `SHA256SUMS.txt`.

### Windows SmartScreen

The setup program is not code-signed, so Windows SmartScreen may show "Windows protected your PC" when you run it. If you downloaded it from this page, choose **More info**, then **Run anyway**.

## License

ScreenCapture and ScreenCaptureLive are Copyright © 2026 David E. Ellis. They are free to download, install and use for personal use or internal business purposes, on any number of computers. You may share exact, unmodified copies free of charge, but you may not sell them, modify them, or reverse engineer them. Screenshots and recordings you make belong to you. They are provided as is, without warranty.

This is only a summary. The [LICENSE](LICENSE) file has the full terms.
