<p align="center">
  <img src="docs/verya.png" width="88" height="88" alt="">
</p>
<h1 align="center">Verya</h1>
<p align="center">
  Save the last 30 seconds of a game, trim the highlight, and make it small enough to share.<br>
  Between games, turn your music into a live wallpaper or a spectrum on your taskbar.
</p>
<p align="center">
  <strong><a href="https://github.com/nothoov/Verya/releases/download/v0.2/Verya-Setup-0.2-x64.exe">Download Verya 0.2 for Windows x64</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/nothoov/Verya/releases/tag/v0.2">Release notes</a>
  &nbsp; · &nbsp; <a href="#updates">Updates</a>
  &nbsp; · &nbsp; <a href="#inside-verya">Screenshots</a>
  &nbsp; · &nbsp; <a href="#shortcuts">Shortcuts</a>
</p>

![Verya's clip library with eight sample videos, thumbnail previews, search, sorting and favorites](docs/screenshots/library.png)

## Install Verya

Verya runs on **Windows 10 or 11 x64** with **.NET Framework 4.8**. Run `Verya-Setup-0.2-x64.exe` and open **Verya** from the Start menu. This installer is unsigned. The [release](https://github.com/nothoov/Verya/releases/tag/v0.2) includes a SHA-256 checksum.

**Already using Verya?** The 0.2 installer was refreshed to add in-app updates. If you have 0.1 or the first 0.2 build, save your replay, finish any recording and exit Verya from the tray. Run the current installer once and keep the existing install folder. Your settings and clips stay in place. The first 0.2 build can't detect a replacement with the same version number.

## Updates

Starting with 0.2, Verya checks GitHub for a stable release each time it starts. Open **Settings → Updates** to see your version, the latest release and the last check time. Choose **Check for updates** to check again.

When a newer version is available, open **Update available** at the top of the app. Read the release notes in Verya, then choose **Update and restart**. You can cancel while the download is in progress.

Verya checks the installer's SHA-256 checksum and version, installs it in the current folder, and reopens automatically. If a recording, replay, import or export is active, finish it first, then select **Update and restart** again.

<details>
<summary>See the Updates screen in Verya 0.2</summary>

![Verya Settings showing the installed and latest versions, last check time, and an Up to date status](docs/screenshots/updates.png)

</details>

## Save your first replay

1. Open **Capture → Recording**. Choose a monitor, game window or capture device, then check the audio source. A monitor recording includes everything visible on that screen.
2. Set **Clip length** and click **Enable replay**. Verya keeps a rolling buffer on disk. The default is 30 seconds.
3. Press <kbd>F8</kbd> after the moment you want to keep. Open **My clips** to play it back. If you just enabled replay, the clip contains only the time captured so far.

For a full session, stop replay first. Press <kbd>F9</kbd> to start recording and press it again to finish.

### Fit a clip into a Discord upload

Open the video, pause at each end of the highlight, and choose **Set start** and **Set end**. Click **Save clip**. In **My clips**, open the new video's **⋯** menu and choose **Compress for Discord**.

Enter the upload limit shown in Discord, then select **Compress**. Verya creates an MP4 beside the original on your PC. Choose **Copy file** and paste it into the chat yourself. Trimming first leaves more room for picture detail.

## Inside Verya

Select a screenshot to see it at full size. The library above uses sample clips.

| Recording and instant replay | 10-band equalizer |
|:--|:--|
| [![Recording controls for the display, frame rate, video encoder and playback audio](docs/screenshots/capture.png)](docs/screenshots/capture.png) | [![Cinema preset with ten frequency bands and automatic preamp](docs/screenshots/equalizer.png)](docs/screenshots/equalizer.png) |
| **MilkDrop · Purple nebula** | **Wallpaper · Synthwave** |
| [![Purple nebula GPU preview with beat response and blending controls](docs/screenshots/milkdrop.png)](docs/screenshots/milkdrop.png) | [![Synthwave sunset preview with motion and brightness controls](docs/screenshots/wallpaper.png)](docs/screenshots/wallpaper.png) |
| **Spectrum wall** | **Themes and scaling** |
| [![Audio spectrum in the Afterglow palette with adjustable bars and sensitivity](docs/screenshots/spectrum.png)](docs/screenshots/spectrum.png) | [![Verya's twelve interface themes, font size, scaling and language controls](docs/screenshots/appearance.png)](docs/screenshots/appearance.png) |

- **Visualizer** previews effects on the display you choose. Try a built-in scene, add your own photos and videos, or blend MilkDrop over a wallpaper.
- **Taskbar** puts a live spectrum beside CPU, GPU and memory readings. You can set up a second strip with its own colors and position.
- **Audio EQ** lets you shape a preset and add 64-bit VST2 effects. Applying it system-wide requires a separate installation of Equalizer APO. The mix stays active after you quit Verya. **Turn EQ off** restores the previous configuration.
- **Upscaling** enlarges a game or video window. Choose fullscreen for one display or windowed mode to keep other apps in view.

## Shortcuts

| Action | Default keys |
|:--|:--|
| Start or stop replay | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F7</kbd> |
| Save a replay clip | <kbd>F8</kbd> |
| Start or stop video recording | <kbd>F9</kbd> |
| Take a screenshot | <kbd>F10</kbd> |
| Start or stop audio recording | <kbd>Ctrl</kbd> + <kbd>F9</kbd> |
| Show or hide the FPS overlay | <kbd>Ctrl</kbd> + <kbd>F10</kbd> |
| Open the side library in Verya | <kbd>Ctrl</kbd> + <kbd>L</kbd> |
| Find a tool in Verya | <kbd>Ctrl</kbd> + <kbd>K</kbd> |

Change global shortcuts under **Settings → Shortcuts**. Videos and audio go to `Videos\Verya` and screenshots go to `Pictures\Verya`. You can change both locations under **Settings → Save folders**.

## Help

**CPU temperature and power** start automatically on supported systems with PawnIO installed. If Windows asks for administrator approval, it applies to the separate CPU reader, which closes when you exit Verya. If you canceled the prompt, open **Taskbar → Sensors → Retry**. The CPU and power checkboxes control which readings appear on the taskbar.

If a recording comes out black, try a short test with the game in borderless or windowed mode. Some protected windows block capture. If a shortcut is already in use, pick another combination in **Settings → Shortcuts**.

[Report an issue](https://github.com/nothoov/Verya/issues/new) with your Windows version, capture source and steps to reproduce the problem. Please leave private recordings and personal details out of public reports.

[All releases](https://github.com/nothoov/Verya/releases) · [Bundled components and credits](docs/Components.txt)
