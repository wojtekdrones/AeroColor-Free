<p align="center"><img src="media/logo.png" width="72" alt="AeroColor"></p>

<h1 align="center">AeroColor Free</h1>
<p align="center">Color grade, stabilize and reframe FPV footage. Your video stays on your device.</p>

<p align="center">
  <a href="https://github.com/wojtekdrones/AeroColor-Free/releases/download/v1.2.0/AeroColor-Setup.exe"><img src="media/windows.svg" height="46" alt="Download for Windows x64"></a>
  &nbsp;
  <a href="https://aerocolor-fpv.slopedhouse10.chatgpt.site/"><img src="media/demo.svg" height="46" alt="Try in browser"></a>
</p>

<p align="center"><a href="README.pl.md">Polski</a> &nbsp; · &nbsp; <a href="https://github.com/wojtekdrones/AeroColor-Free/releases">Releases</a> &nbsp; · &nbsp; <a href="https://github.com/wojtekdrones/AeroColor-Free/issues/new/choose">Report an issue</a></p>

[![Built-in demo before and after the Chrome 35 look](media/comparison.jpg)](https://aerocolor-fpv.slopedhouse10.chatgpt.site/)

*The built-in mountain flight demo with the Chrome 35 look. Drag the divider in the [live editor](https://aerocolor-fpv.slopedhouse10.chatgpt.site/) to compare the same frame.*

## Your first flight

1. **Import an MP4 or MOV** up to 10 minutes long. Pick the original video from the SD card. The matching LRF file is a preview.
2. **Check the look.** Start with Auto Color, choose one of 20 presets or load a 3D `.cube` LUT. For DJI footage, you can select D-Log M, HLG or Normal manually.
3. **Set stabilization strength.** Compare with stabilization off if your camera already smoothed the clip. More stabilization crops more of the frame.
4. **Choose a frame and export.** Keep the original framing, make a 9:16 reel or pick 16:9, 4:5, 1:1 or 2.39:1. Trim the start and end under **More tools**. Export an MP4.

<details>
<summary>See the full editor</summary>

![AeroColor Free editor with the cinematic presets and stabilization controls](media/studio.jpg)

</details>

## New in 1.2

Five new Cinema looks include Chrome 35 and Alpine Jade. For 9:16 reels, use Auto frame or **Pick subject** to follow a distinct feature. Pick it again if the subject disappears behind an obstacle. **My looks** lets you save, download and import `.aerolook` files with color settings, effects and any LUT. Lite preview reduces the rendering load for large clips while keeping the selected export resolution. Gyro stabilization has also been refined for DJI O4 footage with motion data.

## Free and Pro

| Feature | Free | Pro |
| --- | --- | --- |
| Auto Color, presets, LUTs and stabilization | Yes | Yes |
| Clip length | Up to 10 min | Up to 10 min |
| Export | Up to 30 fps | Higher rates on supported devices |
| Playback speed | 1× | 0.25× to 2× in 0.05× steps |
| Watermark | AeroColor Free | None |

This repository distributes the **Free** edition. The Windows download includes Free only. If you have an invitation, open **Codes** in the [web editor](https://aerocolor-fpv.slopedhouse10.chatgpt.site/). Never post a code or private link in an issue.

## Install or use the browser

- **[Windows x64](https://github.com/wojtekdrones/AeroColor-Free/releases/download/v1.2.0/AeroColor-Setup.exe)** · Beta 1.2.0 requires Edge WebView2 Runtime. The installer is unsigned and Windows may show a warning. [Release notes and SHA-256](https://github.com/wojtekdrones/AeroColor-Free/releases/tag/v1.2.0).
- **[Web editor](https://aerocolor-fpv.slopedhouse10.chatgpt.site/)** · Try the demo in a recent Chrome or Edge with WebGL 2 and WebCodecs. H.264 export depends on your device. If a 10-bit HEVC clip fails to open, convert a copy to H.264 8-bit MP4 with AAC audio.
- **Privacy** · Media processing happens locally. The editor keeps recent filenames and saved projects on your device. The Windows app checks for updates online. Invitation checks require internet access.

[Report a bug](https://github.com/wojtekdrones/AeroColor-Free/issues/new/choose) · [Version history](CHANGELOG.md) · [Terms](LICENSE.txt) · [Third-party notices](NOTICE.txt)
