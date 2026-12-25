<p align="center">
  <img src="docs/verya.png" width="86" height="86" alt="">
</p>
<h1 align="center">Verya 0.6</h1>
<p align="center">
  A Windows clipping app for gameplay and screen recordings.<br>
  Enable replay, press <strong>F8</strong> to save the last 30 seconds, then trim the clip or make a smaller copy for Discord.
</p>
<p align="center">
  <strong><a href="https://github.com/nothoov/Verya/releases/download/v0.6/Verya-Setup-0.6-x64.exe">Download Verya 0.6 for Windows x64</a></strong>
  · <a href="https://github.com/nothoov/Verya/releases/tag/v0.6">Release notes</a>
  · <a href="#shortcuts">Shortcuts</a>
  · <a href="#screenshots">Screenshots</a>
  · <a href="https://discord.gg/89YeTh3zgB">Discord</a>
</p>

[![Verya 0.6 clip library with six sample videos, durations, favorites and search](docs/screenshots/library.png)](docs/screenshots/library.png)

## Save your first clip

1. Open **Capture → Recording**. Pick **Desktop monitor** and a display, **Game or window** and a specific window, or **Camera or capture card** and a device.
2. Choose a **Clip length** from 10 seconds to 10 minutes. The default is 30 seconds. For game sound, check **System audio in video** and select your playback device.
3. Click **Enable replay** and look for **Replay on**. Verya keeps recent footage in a rolling buffer on disk.
4. Press **F8** after the moment you want to keep. Open **My clips → Videos** to watch it. Replay keeps running, so you can save another highlight.

**Recording a whole session?** Save any highlights first, stop replay, then press **F9** to start and again to finish. Replay and full recording run separately in 0.6. F8 only saves footage while replay is on.

[![Capture settings for instant replay, video quality, encoder and system audio](docs/screenshots/capture.png)](docs/screenshots/capture.png)

## Trim and share

Right-click a video in **My clips** and select **Play and trim**. Click **Trim clip**, move to each cut point, and use **Set start** and **Set end**. Choose **Save clip** to export your selection.

To make a smaller copy, right-click the video and select **Compress for Discord**. Choose your upload limit or enter a custom size, then click **Compress**. Verya saves a new MP4 next to the original. You choose where to share it.

[![Compress for Discord with preset upload limits and a custom size option](docs/screenshots/compression.png)](docs/screenshots/compression.png)

## Shortcuts

| Action | Default keys |
| --- | --- |
| Save a replay clip | **F8** |
| Start or stop video recording | **F9** |
| Take a screenshot | **F10** |
| Start or stop audio recording | **Ctrl + F9** |
| Start or stop replay | **Ctrl + Shift + F7** |
| Open the library | **Ctrl + Shift + F11** |

Change these under **Capture → Shortcuts**. If a game already uses a key, select its binding and press a different combination. **Restore defaults** resets all six.

With Verya in focus, **Ctrl + L** opens the side library, **Ctrl + K** searches the app, and **Ctrl + ,** opens Settings. Closing the window keeps Verya in the system tray with global shortcuts available. To quit, right-click the tray icon and choose **Exit Verya**.

## Screenshots

Click an image to view it at full size.

| [![Keyboard shortcuts](docs/screenshots/shortcuts.png)](docs/screenshots/shortcuts.png) | [![Upscaling with window selection and Auto-Tune](docs/screenshots/upscaling.png)](docs/screenshots/upscaling.png) | [![Verya 0.6 settings](docs/screenshots/settings.png)](docs/screenshots/settings.png) |
| :---: | :---: | :---: |
| **Shortcuts** | **Upscaling** | **Settings** |

**Upscaling** works independently of recording. Choose an open game or video window, adjust the scaling and color settings, and save a profile for next time. Use **Desktop monitor** capture to record the scaled result.

## Install and update

Verya runs on 64-bit Windows 10 and 11 with .NET Framework 4.8. Run **Verya-Setup-0.6-x64.exe** and choose an installation folder. The installer is unsigned. You can compare its SHA-256 hash with [SHA256SUMS.txt](https://github.com/nothoov/Verya/releases/download/v0.6/SHA256SUMS.txt).

**Upgrading from 0.5?** If you used its equalizer, select **Audio EQ → Turn EQ off** in the old app first. Save your clips, stop recording and replay, then choose **Exit Verya** from the tray. Run the installer in your existing folder and review **Capture → Shortcuts** and **Capture → Save folders**. See the [0.6 release notes](https://github.com/nothoov/Verya/releases/tag/v0.6) for changes to recording modes and desktop features.

Download future updates from [Releases](https://github.com/nothoov/Verya/releases). For help, [join Discord](https://discord.gg/89YeTh3zgB) or [report an issue](https://github.com/nothoov/Verya/issues) with your Windows version, capture source and steps to reproduce the problem.

[Bundled components and credits](docs/Components.txt)
