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

## Lossless capture and faster exports

**Archival lossless** is now the default recording profile. It saves FFV1 video and FLAC audio in MKV. Check free disk space before recording a full tape. On upgrade, VHScord selects Archival for built-in presets and keeps Custom settings. You can switch profiles at any time.

| Editor format | Best use |
| --- | --- |
| **MP4 · High quality** (default) | Share exact cuts on PCs, phones and TVs. Progressive H.264 and AAC, targeting 4.5 Mbps video and 192 kbps audio. |
| **MP4 · Compact** | Smaller files. Targets 2.4 Mbps video and 160 kbps audio, roughly 96 MB per five minutes. |
| **MKV · Fast copy** | Keep the original video packets and process only the audio. Review any keyframe adjustments before export. |
| **MKV · Lossless** | Exact cuts with FFV1 and FLAC, preserving interlacing. |
| **MKV · 10-bit** | Progressive video encoded on the CPU with lossless audio. |

**Use GPU when available** is on by default for MP4. VHScord tests NVIDIA NVENC, Intel Quick Sync and AMD AMF and uses the CPU if needed. The progress line shows the encoder. Both MP4 modes are lossy. Size and visual quality vary with tape noise and motion.

**Audio offset · All clips** applies one adjustment to the whole timeline, even after splitting it. Press **Set** to listen. The original recording stays intact.

## Support VHScord

The yellow [Buy Me a Coffee](https://buymeacoffee.com/vfxeugene) button is beside the Live capture and Recordings tabs. It opens the creator’s page in your browser only when clicked.

After a successful export, VHScord shows one optional reminder for the whole batch. Choose **Not now** to dismiss it or check **Don't show again** to turn it off. You can turn it back on under **Settings → After export → Show donation reminder**.

## Recordings gallery

Open **Recordings** and click a thumbnail to edit. The gallery lists original recordings and excludes edited exports. Older entries without a capture filename or recording log may need to be added again.

Click the **trash icon** in the top-right corner of a thumbnail to remove it from **Recordings**. The video file stays on disk. You can also select a recording with the keyboard and press **Delete**, or right-click and choose **Remove from gallery**.

Use **Undo removal** above the thumbnails to bring back the last recording. Use **Add files** to restore an earlier removal. Removals persist across refreshes and restarts, even if the diagnostic log is unavailable.

## Editor shortcuts

| Key | Action |
| --- | --- |
| **J** | Play backward or stop |
| **K** or **Space** | Stop either direction or play forward |
| **L** | Play forward or stop |
| **Ctrl+X** | Split at the playhead |
| **[** | Set the selected clip’s start |
| **]** | Set the selected clip’s end |
| **Ctrl+Z** | Undo the last edit |

Undo steps back through up to 50 splits, trims, joins, renames, export selections and audio offsets per recording while the editor is open. It leaves exported files intact. When you edit text, **Ctrl+X** cuts text and **Ctrl+Z** undoes typing.

Press **J** or **L** to switch direction while playing. Stopping keeps the playhead in place. Press **J** at the start to play from the end. Clear **Audio** for silent playback. You can still type these keys in clip names and paths.

## Correct audio sync

Move the playhead to a clear sound cue. Enter an **Audio offset** in milliseconds and click **Set** beside **Reset**. This turns on audio and plays forward from the playhead with the correction. If speech comes after the lips move, try **−100 ms** to bring it forward. If speech comes first, try **+100 ms** to delay it. **Reset** returns to zero.

Export to save the correction in a new file. The offset applies to every selected clip from the current recording. Video timing stays fixed. Where the shifted audio runs past the start or end of the source, VHScord fills the gap with silence. The original recording stays intact.

## Split a tape into episodes

When a recording finishes, **Edit recording** opens automatically. Choose **Back to capture** if you just want to keep the full recording. To edit an existing MKV or MP4 recording, choose **Edit…** on the toolbar or right-click it in **Recording history**.

1. **Mark the episodes.** Play the recording or drag the timeline to the start of the second episode. Choose **Split here**. Repeat at the start of each following episode. Three splits give you four clips.
2. **Fine-tune the cuts.** Use the frame and second buttons or enter a time. Select a clip and use **Set start** or **Set end** to trim it. Uncheck sections you want to skip.
3. **Name and save.** Double-click the filenames, choose a folder and select **Export 4 clips**. Use **Open folder** to find your exported clips.

The original recording stays intact. All export modes except Fast copy use exact timeline cuts. Fast copy leaves the timeline unchanged. Export before closing the editor to keep your work. If the recorder split a tape across several files, choose each part and export it separately.

## Launching and updating

Keep **VHScord-Launcher.exe** on your desktop and install VHScord on any writable drive. The launcher remembers the folder for your Windows account. Hold **Shift** while opening the launcher to choose a different location. Selecting a new folder leaves your old installation in place.

When a verified update is ready, VHScord asks before restarting. **Install now** applies the update and reopens the app. **Later** keeps your current version, even when you exit. Use the update button on the toolbar to return to the prompt. If you are recording or editing, the prompt waits until you return to capture.

Already using v0.2.1? That version installs the update on exit when automatic updates are enabled. Download the latest launcher separately to get the folder picker.

VHScord runs offline after setup. Recordings stay on your PC. Input settings lock during a recording or performance test and unlock when the file is finalised. You can manage update checks in **Settings**.
