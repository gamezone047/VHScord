<p align="center">
  <img src=".github/vhscord.png" width="84" height="84" alt="">
</p>
<h1 align="center">VHScord</h1>
<p align="center">
  Turn VHS tapes into digital video on Windows.<br>
  Keep a lossless archive or make a smaller copy for everyday viewing.
</p>

<p align="center">
  <a href="https://github.com/gamezone047/VHScord/releases/latest/download/VHScord-Launcher.exe"><img src=".github/download.png" alt="Download VHScord for Windows 10 and 11, 64-bit" width="284" height="72"></a>
</p>
<p align="center">
  <a href="https://github.com/gamezone047/VHScord/releases/latest/download/VHScord-Launcher.exe">VHScord-Launcher.exe</a> &nbsp;·&nbsp;
  <a href="https://github.com/gamezone047/VHScord/releases/latest">Release notes</a>
</p>

## From tape to file

Connect your VCR to a compatible USB or PCIe video capture device. VHScord opens the live preview automatically so you can check the picture and listen to the tape before you start recording.

- **Preserve the original.** Archival lossless keeps the captured resolution and interlacing with FFV1 video and PCM or FLAC audio.
- **Save space.** Balanced, Ultra and Compact use 10-bit AV1. Double-rate deinterlacing produces smooth motion at 50 fps for PAL or 59.94 fps for NTSC.
- **Check the signal.** Watch audio levels, dropped frames, audio/video sync and remaining disk space as you record.
- **Compare adjustments.** Drag the split-screen divider to see how cropping, colour correction and noise reduction affect the picture.

## Your first recording

1. **Run the launcher.** Choose an installation folder and confirm the full path. The launcher downloads and verifies the app and its libraries. Complete the Microsoft Visual C++ prompt if it appears.
2. **Choose your inputs.** Preview stays on while you change inputs. Choose the video device, audio source and capture mode directly. The picture may pause briefly while the driver reconnects. For the yellow RCA video cable, choose Composite if your adapter offers that setting.
3. **Play the tape.** Turn on **Monitor audio** to listen. Check the picture and audio meters, then choose a recording profile and output folder. Select **Edit as Custom** to adjust encoder settings.
4. **Record a short test.** Press **F9** to start and **F10** to stop. Check playback in the editor before recording the whole tape.

## Split a tape into episodes

When a recording finishes, **Edit recording** opens automatically. Choose **Back to capture** if you just want to keep the full recording. To edit an existing MKV or MP4 recording, choose **Edit…** on the toolbar or right-click it in **Recording history**.

1. **Mark the episodes.** Play the recording or drag the timeline to the start of the second episode. Choose **Split here**. Repeat at the start of each following episode. Three splits give you four clips.
2. **Fine-tune the cuts.** Use the frame and second buttons or enter a time. Select a clip and use **Set start** or **Set end** to trim it. Uncheck sections you want to skip.
3. **Name and save.** Double-click the filenames, choose a folder and select **Export 4 clips**. Use **Open folder** to find the separate MKV files.

The original recording stays intact. Export re-encodes each clip for precise cuts. Lossless FFV1 preserves interlaced video and can create large files. Progressive recordings also offer a smaller 10-bit option. Export before closing the editor to keep your work. If the recorder split a tape across several files, choose each part and export it separately.

## Launching and updating

Keep **VHScord-Launcher.exe** on your desktop and install VHScord on any writable drive. The launcher remembers the folder for your Windows account. Hold **Shift** while opening the launcher to choose a different location. Selecting a new folder leaves your old installation in place.

When a verified update is ready, VHScord asks before restarting. **Install now** applies the update and reopens the app. **Later** keeps your current version, even when you exit. Use the update button on the toolbar to return to the prompt. If you are recording or editing, the prompt waits until you return to capture.

Already using v0.2.1? That version installs the update on exit when automatic updates are enabled. Download the latest launcher separately to get the folder picker.

VHScord runs offline after setup. Recordings stay on your PC. Input settings lock during a recording or performance test and unlock when the file is finalised. You can manage update checks in **Settings**.
