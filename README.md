<p align="center">
  <img src="docs/verya.png" width="88" height="88" alt="">
</p>
<h1 align="center">Verya</h1>
<p align="center">
  Press <strong>F8</strong> to save the play you just made, even during a full recording.<br>
  Between games, turn your music into a live wallpaper or a spectrum on your taskbar.
</p>
<p align="center">
  <strong><a href="https://github.com/nothoov/Verya/releases/download/v0.5/Verya-Setup-0.5-x64.exe">Download Verya 0.5 for Windows x64</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/nothoov/Verya/releases/tag/v0.5">Release notes</a>
  &nbsp; · &nbsp; <a href="https://discord.gg/89YeTh3zgB">Discord support</a>
  &nbsp; · &nbsp; <a href="#updates">Updates</a>
  &nbsp; · &nbsp; <a href="#inside-verya">Screenshots</a>
  &nbsp; · &nbsp; <a href="#shortcuts">Shortcuts</a>
</p>

[![Verya recorder with game detection, a 30-second clip length, and automatic replay storage](docs/screenshots/capture.png)](docs/screenshots/capture.png)

## Save your first clip

1. In **Capture → Recorder**, choose **Game or window** and **Auto-detect game**. Choose **Instant replay** under **Auto recording**. To record the desktop instead, select a monitor and click **Enable replay**.
2. Set **Clip length** and launch your game. Check that Verya says **Replay on**. A new profile starts at one minute. The screenshots show a 30-second setup.
3. After the moment you want, press **F8**. Verya saves the available footage to **Library** while replay continues. Save before you close the game.

For longer videos, press **Alt+F7** to start or stop recording. Press **F8** during the session to save a separate clip and mark that moment on the timeline. **Shift+F8** adds just the bookmark.

## Set quality and storage

For 1080p at 60 FPS, start with **Capture → Quality → Standard**. Choose **Low** for a lighter load, **High** for 1440p, or adjust the resolution, frame rate and bitrate individually. **Match game** follows the frames delivered by Windows up to the display refresh rate. A game or display stall can still show up in a recording.

Under **Capture → Recorder → Recording buffer**, choose where Verya keeps recent gameplay.

| Mode | How replay works |
| --- | --- |
| Automatic | Checks estimated buffer size, free memory and temporary drive space when replay starts. Larger buffers use disk when space allows. |
| Memory (RAM) | Keeps compressed video in memory. Avoids continuous disk writes. The limit under **Capture → PC storage** can shorten the available replay. |
| Disk | Writes temporary segments while replay is running. Uses less RAM. |

Your saved clips and recordings go to disk in all three modes. Verya copies the encoded video and audio when saving a replay. It can cut near a keyframe, so the length may vary slightly.

### Fit a clip into a Discord upload

Open the video, pause at each end of the highlight, and choose **Set start** and **Set end**. Click **Save clip**. In **Library**, open the new video's **⋯** menu and choose **Compress for Discord**.

Enter the upload limit shown in Discord, then select **Compress**. Verya creates an MP4 beside the original on your PC. Choose **Copy file** and paste it into the chat yourself. Trimming first leaves more room for picture detail.

## Inside Verya

Select a screenshot to see it at full size.

| Library | Capture quality |
| --- | --- |
| [![Library and first clip walkthrough](docs/screenshots/first-clip.png)](docs/screenshots/first-clip.png) | [![Recording presets, custom resolution and encoder controls](docs/screenshots/quality.png)](docs/screenshots/quality.png) |
| **Game and microphone audio** | **Sound alerts** |
| [![System audio and microphone controls](docs/screenshots/audio.png)](docs/screenshots/audio.png) | [![Sound alert volume and clip sound selection](docs/screenshots/sound-alerts.png)](docs/screenshots/sound-alerts.png) |
| **In-game notifications** | **10-band equalizer** |
| [![Choose a notification corner and display time](docs/screenshots/overlay.png)](docs/screenshots/overlay.png) | [![Equalizer presets and ten frequency bands](docs/screenshots/equalizer.png)](docs/screenshots/equalizer.png) |

Use **Settings → Notifications** to pick the events you want to see or hear. **Sound alerts** controls volume. **Overlay** lets you choose any corner of the display and preview an alert.

### More tools

- **Visualizer** previews effects on the display you choose. Try a built-in scene, add your own photos and videos, or blend MilkDrop over a wallpaper.
- **Taskbar** puts a live spectrum beside CPU, GPU and memory readings. You can set up a second strip with its own colors and position.
- **Audio EQ** lets you shape a preset and add 64-bit VST2 effects. Applying it system-wide requires a separate installation of Equalizer APO. The mix stays active after you quit Verya. **Turn EQ off** restores the previous configuration.
- **Upscaling** uses xLabsScaler to enlarge a game or video window. Choose fullscreen for one display or windowed mode to keep other apps in view.

## Shortcuts

| Action | Default shortcut |
| --- | --- |
| Save a replay, or save a clip and bookmark during a recording | **F8** |
| Add a bookmark only | **Shift+F8** |
| Start or stop a full recording | **Alt+F7** |
| Start or stop instant replay | **Ctrl+Shift+F7** |
| Take a screenshot | **F7** |
| Switch to the game in front | **F10** |
| Start or stop audio recording | **Ctrl+F9** |
| Show or hide the FPS overlay | **Ctrl+F10** |
| Open Library | **Ctrl+Shift+F11** |
| Open the side library in Verya | **Ctrl+L** |
| Find a tool in Verya | **Ctrl+K** |

Change global shortcuts in **Capture → Hotkeys**. Choose save folders in **Capture → PC storage**. Existing profiles can keep their own shortcuts and clip lengths.

## Install Verya

Verya runs on **Windows 10 or 11 x64** with **.NET Framework 4.8**. Run `Verya-Setup-0.5-x64.exe` and open **Verya** from the Start menu. This installer is unsigned. The [release](https://github.com/nothoov/Verya/releases/tag/v0.5) includes a SHA-256 checksum.

**Already using Verya?** In **Settings → Updates**, choose **Check for updates**, then **Update and restart**. If your build lacks that option, save your replay, finish any recording, exit Verya from the tray and run the 0.5 installer in your existing folder. Your settings and clips stay in place.

## Updates

Starting with 0.2, Verya checks GitHub for a stable release each time it starts. Open **Settings → Updates** to see your version, the latest release and the last check time. Choose **Check for updates** to check again.

When a newer version is available, open **Update available** at the top of the app. Read the release notes in Verya, then choose **Update and restart**. You can cancel while the download is in progress.

Verya checks the installer's SHA-256 checksum and version, installs it in the current folder, and reopens automatically. If a recording, replay, import or export is active, finish it first, then select **Update and restart** again.

## Help

Open **Settings → Updates → Support** in Verya 0.5 or [join the Verya Discord](https://discord.gg/89YeTh3zgB) for help with recording, replay, and setup.

**CPU temperature and power** start automatically on supported systems with PawnIO installed. If Windows asks for administrator approval, it applies to the separate CPU reader, which closes when you exit Verya. If you canceled the prompt, open **Tools → Taskbar** and choose **Retry** in the sensor settings. The CPU and power checkboxes control which readings appear on the taskbar.

If a recording comes out black, try a short test with the game in borderless or windowed mode. Some protected windows block capture. If a shortcut is already in use, pick another combination in **Capture → Hotkeys**.

[Report an issue](https://github.com/nothoov/Verya/issues/new) with your Windows version, capture source and steps to reproduce the problem. Please leave private recordings and personal details out of public reports.

[All releases](https://github.com/nothoov/Verya/releases) · [Bundled components and credits](docs/Components.txt)
