<p align="center"><img src="media/logo.png" width="72" alt="AeroColor"></p>

<h1 align="center">AeroColor Free</h1>
<p align="center">Give phone, camera and drone videos a new look. Color, stabilize and crop locally on your device.</p>

<p align="center">
  <a href="https://github.com/wojtekdrones/AeroColor-Free/releases/download/v1.4.0/AeroColor-Setup.exe"><img src="media/windows.svg" height="46" alt="Download for Windows x64"></a>
  &nbsp;
  <a href="https://aerocolor-fpv.slopedhouse10.chatgpt.site/"><img src="media/demo.svg" height="46" alt="Try in browser"></a>
</p>

<p align="center"><a href="README.pl.md">Polski</a> &nbsp; · &nbsp; <a href="https://github.com/wojtekdrones/AeroColor-Free/releases">Releases</a> &nbsp; · &nbsp; <a href="https://github.com/wojtekdrones/AeroColor-Free/issues/new/choose">Report an issue</a></p>

[![Built-in demo before and after the Chrome 35 look](media/comparison.jpg)](https://aerocolor-fpv.slopedhouse10.chatgpt.site/)

*Try the mountain demo in the [web editor](https://aerocolor-fpv.slopedhouse10.chatgpt.site/). Choose **Split** and drag the divider to compare the original frame with the Chrome 35 look.*

## Edit your first video

1. **Import video** opens an MP4 or MOV up to 10 minutes long. For DJI clips, use the original MP4. The matching LRF is a preview.
2. **Check the colors.** Auto Color analyzes your clip. Try a recommended look, browse all 20 presets or load a 3D `.cube` LUT. Choose your input profile manually if needed.
3. **Turn on stabilization if the camera shakes.** It starts off for new clips. Try 50% and watch a moving shot. Increase the strength if needed, keeping an eye on how much of the edges you lose.
4. **Choose a format and export.** Keep the original, make a 9:16 reel or choose 16:9, 4:5, 1:1 or 2.39:1. Under **More tools**, trim the clip or track a subject. Select **Export** to save an MP4.

<details>
<summary>See the full editor</summary>

![AeroColor Free editor with the cinematic presets and stabilization controls](media/studio.jpg)

</details>

## What's new in 1.4.0

- Switch between **Original**, **Split** and **Effect** to check your edit. Auto Color makes fewer adjustments to well-balanced scenes and suggests looks for your footage.
- Open **Advanced colors** to adjust one color in **Palette**, tint shadows, midtones and highlights with **Wheels**, or match the mood of a reference **Photo**. Use a JPG, PNG or WebP up to 32 MB and 64 megapixels.
- Stabilization handles pans and gaps in motion tracking more smoothly. It uses compatible gyro data from DJI O4 or Avata 2 when available. For other footage, including vertical phone video, the editor tracks details in the image. Let the first analysis finish, then adjust strength without scanning the clip again.
- Select English, Polish, German or Spanish in the header. The licence is available in English and Polish.

**Save your look.** Use **My looks** to share a `.aerolook` file. It includes your adjustments, any LUT and color measurements from a reference photo. The photo, its filename and the video stay on your device. Keep your original clip to reopen a saved project.

## Free and Pro

| Feature | Free | Pro |
| --- | --- | --- |
| Auto Color, advanced colors, presets, LUTs and stabilization | Yes | Yes |
| Clip length | Up to 10 min | Up to 10 min |
| Export | Up to 30 fps | Higher rates on supported devices |
| Playback speed | 1× | 0.25× to 2× in 0.05× steps |
| Watermark | AeroColor Free | None |

This repository distributes the **Free** edition. The Windows download includes Free only. If you have an invitation, open **Codes** in the [web editor](https://aerocolor-fpv.slopedhouse10.chatgpt.site/). Never post a code or private link in an issue.

## Install or use the browser

- **[Windows x64](https://github.com/wojtekdrones/AeroColor-Free/releases/download/v1.4.0/AeroColor-Setup.exe)** · Beta 1.4.0 requires Edge WebView2 Runtime. The installer is unsigned and Windows may show a warning. [Release notes and SHA-256](https://github.com/wojtekdrones/AeroColor-Free/releases/tag/v1.4.0).
- **[Web editor](https://aerocolor-fpv.slopedhouse10.chatgpt.site/)** · Try the demo in a recent Chrome or Edge with WebGL 2 and WebCodecs. H.264 export depends on your device. If a 10-bit HEVC clip fails to open, convert a copy to H.264 8-bit MP4 with AAC audio.
- **Privacy** · Media processing happens locally. The editor keeps recent filenames and saved projects on your device. The Windows app checks for updates online. Invitation checks require internet access.

[Report a bug](https://github.com/wojtekdrones/AeroColor-Free/issues/new/choose) · [Version history](CHANGELOG.md) · [Terms](LICENSE.txt) · [Third-party notices](NOTICE.txt)
