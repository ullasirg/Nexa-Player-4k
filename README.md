NEXA Player — Windows 11 project
NEXA Player is a Windows desktop launcher/interface for mpv. mpv provides broad format support through FFmpeg and GPU video rendering. This package is source + Windows build scripts; it is not yet a precompiled installer.
What it does
Opens common video containers/codecs supported by the supplied mpv build.
Uses mpv's `gpu-next` / `gpu` renderer and high-quality EWA Lanczos scaling.
Attempts NVIDIA NVDEC hardware decoding, falling back when unavailable.
Optional conservative denoise and debanding.
Brightness, contrast, saturation and gamma controls.
Subtitle and audio-track selection are available in the mpv playback window (mpv keyboard controls/menu).
Important quality notes
Upscaling enlarges the image; it cannot guarantee genuine missing 4K detail.
This first version uses high-quality GPU scaling, not a trained AI super-resolution model.
Noise reduction can soften fine detail. Turn it off for clean sources.
NVDEC support depends on the exact NVIDIA GPU, driver, codec and mpv build.
HDR output depends on the monitor, Windows HDR settings, driver and video renderer.
Build on Windows 11
Install 64-bit Python 3.11 from https://www.python.org/downloads/windows/ (enable Add Python to PATH).
Download a current Windows 64-bit mpv build from https://mpv.io/installation/ or the mpv Windows builds linked there.
Extract the mpv package into this project folder so that `mpv\mpv.exe` exists. Keep all DLLs and support folders from that archive.
Right-click `build_windows.ps1` and run with PowerShell, or open PowerShell in this folder and run:
`Set-ExecutionPolicy -Scope Process Bypass`
`.\build_windows.ps1`
The app will be created in `dist\NEXAPlayer\NEXAPlayer.exe`.
For a setup installer, install Inno Setup from https://jrsoftware.org/isinfo.php and run `installer\make_installer.ps1`.
The installer output will be in `installer\Output\NEXAPlayer-Setup.exe`.
Run from source
```powershell
py -m pip install -r requirements.txt
py app.py
```
Notes
The mpv executable and its DLLs are separate third-party components and retain their own licenses. Review the license included with the mpv build you download.
Do not download mpv binaries from unofficial mirrors.
Windows Defender may warn about locally built unsigned applications. This project is not code-signed.
Recommended profile: Desktop NVIDIA GeForce GTX 1650 (16 GB system RAM)
This project is configured conservatively for a desktop GTX 1650:
NVDEC hardware decoding is requested for supported codec/profile combinations; mpv may fall back when unsupported.
High-quality EWA Lanczos scaling is used by the GPU renderer.
Debanding is enabled in the Best Quality preset.
Denoise is off by default to avoid erasing fine texture and detail. Enable it only for visibly noisy or grainy footage.
The GTX 1650 is not assumed to provide a dedicated AI super-resolution feature in this application. The current build uses high-quality conventional scaling, not neural 4K reconstruction.
For 4K playback, performance depends on the exact video codec, bit depth, chroma format, bitrate, driver, and display output. Some demanding 4K HEVC/10-bit or AV1 files may not be hardware-decoded by this GPU; mpv will use an available fallback, which can be CPU-intensive.
