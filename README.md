# GameCentral for Windows 11

Record a game, find the moment you want, and cut a clip without leaving the app. Recordings and editing drafts stay on your PC. Sharing is optional.

**[Download GameCentral for Windows x64](https://github.com/nsakowski89/GameCentral/releases/latest)** · [Release history](https://github.com/nsakowski89/GameCentral/releases)

**Already installed?** Open **Settings → Check for updates → Update and restart**. GameCentral verifies the download against GitHub’s release digest. Versions through 2.7.1 may require you to finish gaming for this upgrade. Starting with 3.1.1, choose to update while the game stays open or wait until after play. Updating immediately finishes your current recording and restarts GameCentral. Save any replay you want to keep first. Windows Installer can take focus. Resume recording with the shortcut after restart.

## New in 4.0.0

- Open **Library** for a list of recordings with a player on the right. Choose **All games** to search, with four results visible before scrolling. Switch to **Grid** for larger covers. Right-click a video to edit, favorite, share, archive or open its folder.
- Choose the sun or moon for light or dark mode. Click the colored dot beside them to pick an accent, try eight presets or paste a six-digit hex code like `#205EF6`. Preview the color and select **Apply color**. The sidebar button switches between labels and icons.
- **Recorder > Organize by game** is on by default. New recordings and highlights go into a game folder under the location you chose. Existing files stay in place and remain in Library. Edits stay with their source. Unrelated folders are skipped, so a new folder may get a number. Moving a standalone game can also start a new folder.
- In **Studio**, right-click the timeline to mark a moment, split a shot or trim. Right-click an audio track to hear it solo, set export volume or mute a section. Solo affects preview only.

## Diagnostics

**Settings > Diagnostics** lets you review a small text report when something goes wrong. GameCentral keeps the five most recent automatic issue reports on your PC. Nothing is sent automatically.

1. Select **Latest issue** to review a detected problem, or **Current report** when you noticed something the app missed. Refresh after a recording retry to see what happened next.
2. Select **Save .txt** and choose a new file name. You can also use **Open folder** to find earlier reports. Review the text before sharing.
3. Attach the file to your support conversation and describe what you expected to happen.

Reports include timing in UTC, software versions, error categories and recent events. When available, they include recording progress, audio track types, free space and recent performance readings. They leave out media, file paths, names of games and accounts, and raw error messages. If a previous recording has no clean close, the next launch can flag a possible interruption. Some failures prevent writing a report.

## Covers and recording recovery

**Covers during play.** Open Library or Studio after saving a highlight or stopping a session. A still cover loads as soon as the file is ready. Queued and Processing labels show progress. Older blank covers fill in one at a time as you browse. Motion previews wait until you are idle. Select Cinematic or Compact in **Appearance** to see covers. Minimal skips this work.

**Recording recovery.** Full sessions can ride out longer audio delays. If Windows disconnects an input, GameCentral can keep recording the other tracks and warn you that the lost track is silent. Check your device and start a new recording to bring it back.

After a recoverable interruption, return to the same game within a minute. GameCentral can try twice to start a new part with the original sources. You may see a gap between parts. Choose **Cancel retry** to stay stopped. A manual stop, an app update, low disk space or closing the game ends the recording. This retry is for full sessions only. A small local log keeps stop times, reasons, durations and whether a retry was queued.

## Automatic game selection

GameCentral can pick a newly detected game and start recording without adding a profile first. Detection checks the game window and local installation files. This includes games that use a custom player like ARC Raiders.

1. In **Recorder → Audio rules**, check your default tracks and save.
2. Choose **Auto-record new games** or **Use my tracks for new games** in Recorder. Review the audio sources and confirm once. If the button already shows **New games: auto on**, setup is complete.
3. Leave GameCentral open or in the tray and play with the game in front for a few seconds. Home and Recorder show the game. You can stop and resume from Home, Recorder or Library.

Only strong matches start automatically. When several games are open, bring the one you want to the front. An active recording stays on its original game. A detected game appears as a temporary choice in Recorder, without enabling Game Booster actions. Saved game settings, exclusions and manual stops still apply. Some protected or unusual games may require manual selection or may block capture.

If Discord is closed at automatic start, a notice explains that its track was skipped. The next session checks again. Computer mix is only used if selected. Get permission before recording conversations.

## Smart Recap and editing

### Smart Recap makes a video after you play

1. Open **Smart Recap** in the sidebar. Set **After recording** to **30 seconds**, **1 minute** or **3 minutes**. Choose a soundtrack and wide or vertical video. Select **Save settings**.
2. Record a full session at least that long. Stop recording whenever you like. The original appears in Library immediately. Leave GameCentral open or in the tray so it can make the recap after the game closes.
3. Open the recap button to **Watch**, **Regenerate** or **Share to YouTube**. Each version is a separate MP4 under **Library → Exports**. A recap never uploads on its own.

Automatic recaps and microphone analysis start off. The queue is local and survives a restart. Processing yields to detected games and capture. A canceled render starts over when idle. Saving recap settings clears the pending queue. Saved videos stay intact. If the queue pauses, check the source, free space and media tools and use **Retry**. Replay-only mode is for manual highlights.

### Make a reel from an existing video

Open the recording in Watch or Editor and choose **Find highlights**. Choose a length to process the full session. For manual edits, **Review suggestions** works on the trim. Your recording and drafts stay intact.

- **Moments** use motion, quick visual changes and game-sound peaks. Repetitive and static footage gets less weight. Optional microphone volume peaks can help time cuts. The local scan samples up to four minutes of pictures across longer footage. It can miss action or include menus. It cannot identify specific game events or interpret speech.
- **Sound** uses 36 original instrumental cues. Choose automatic selection or a cinematic, electronic, rock, chill or intense style. Music dips under loud game sound. You can also use a local soundtrack up to 256 MB that you have permission to share. Imported music can be looped or trimmed. Its beat is not inferred.
- **Picture** includes an optional animated title, action slow motion where there is enough footage and 9:16 motion-guided cropping. Export is 1920×1080 or 1080×1920 at 60 fps. **Compare** shows matching original and finished frames side by side. **Regenerate** saves a new cut and keeps the old one.
- **Sharing** suggests an editable title and description for recognized reels. The single reel soundtrack includes music and enabled, labeled game audio. Separate microphone, Discord and computer mix tracks stay out. Game audio can still include voice chat. Review before sharing.

### Make it yours

Use **Appearance** in the sidebar for eight color presets, a custom hex color, Cinematic hover previews, a Compact list or Minimal mode without thumbnail processing. Hover previews wait while you play. The six main sections are Home, Library, Studio, Recorder, Game Booster and Settings. Performance and App review are at the bottom of the sidebar.

### Set recording audio once and make exceptions

- Open **Recorder → Audio rules**. Check your default tracks, turn on **Use my default audio for newly detected games** and choose **Save rules**. This applies to future shortcut and automatic recordings. It does not enable game detection or auto-recording.
- The switch starts off. With it off, unlisted games record just game audio, or silence when the default Game track is off.
- For a different mix, add or select a game in Recorder and open **Audio rules**. Check **Override defaults for this game**, pick its tracks and save. Leave all four tracks off for a silent recording. Uncheck the override to use defaults again.

## While playing

- **Ctrl+Alt+R** starts or stops recording. **Alt+Shift+F8** saves a highlight by default. Finished sessions and saved clips appear in Library while you play. Open a clip and press Play to watch it. During gaming the player opens paused and muted.
- **Recorder → Games & alerts** lets you choose a shortcut, overlay notifications and optional game discovery. Exclusive fullscreen can hide notifications. Automatic capture of newly detected games is a separate choice. Only strong matches can start automatically. Check **Audio rules** before enabling additional tracks. Game audio can include voice chat.
- For a missed game, choose **Add game**. Listed games use your recording rules and audio choices. A manual stop pauses automatic capture until that game exits.
- **Recorder → Replay & more** lets you keep full sessions or a rolling replay of 30, 60 or 120 seconds. Save highlights before stopping replay. Clips can start at a nearby keyframe. Temporary replay files use disk space. Use **Recover** to try to save a playable copy of an interrupted recording or failed replay. Empty files have no frames to recover.

## From a session to a clip

| In GameCentral | What you can do |
| --- | --- |
| **Recorder** | Record a game window, save a highlight with a shortcut, and capture game, microphone and Discord audio on separate tracks. Check the selected inputs before playing. |
| **Library → Play** | Watch in the app, jump five seconds, switch listening sources, loop a moment or go full screen. |
| **Find highlights** | Pick a length for an automatic reel or choose **Review suggestions** to build your own montage. |
| **Studio → Montage** | Cut out sections, join up to 24 parts, choose sound, add captions and fades or make a vertical video. Added clips start muted. The player monitors source trims. Review effects in the saved montage. |
| **Edit clip** | Drag the gold handles to trim. Right-drag or Shift-drag the filmstrip to slide the video beneath the handles. Choose **M** to leave a track out or drag across a waveform to silence only that section. Save a draft and come back later. |
| **Save clip** | Make a separate MP4 under **Library → Exports**. Included tracks are mixed together. The original keeps all its tracks. |
| **Share** | Choose **Prepare & open YouTube** to use your browser account. Direct uploads require an optional desktop client. Unlisted links can be reshared. Check visibility in Studio before sending a link. |

Record voices separately if you want to remove them later. A single computer mix already combines everything it captured.

## Game Booster and performance

Choose a game and run **Smart scan**. Review measured CPU and memory use. Balanced prioritizes recurring load. Performance includes lighter loads under pressure. Custom lets you select your own rules. Use **Preview and save** to approve your own plan. Enable automatic detection for future launches or choose **Boost now** for an open game. Protected apps stay view-only. GameCentral can minimize supported windows or request a graceful close and reopen eligible apps after play. Save work first. Reopening an app cannot restore every document or session. CPU and RAM figures describe current use. Actual performance depends on your PC, game and settings.

Under **Recorder → Replay & more** you can turn on adaptive recording and optional local reports. When GPU pressure persists, GameCentral slows optional previews and monitoring. With both options enabled, two recent pressured sessions and a fresh load check can influence the next recording preset. This leaves an active encoder running. Open **Game Booster → Sessions** to compare readings, see recurring background CPU use and check game timing and capture gaps. A gap at capture is a timing signal, not proof of a stutter in the saved file. Results can vary with the game scene and other applications.

Use **Performance → Sessions** to review optional local reports. Enable reports in **Recorder → Replay & more**. Game FPS needs supported frame timing data. For a more controlled recording comparison use **Recorder → Benchmark**.

## First installation

1. Open the [latest release](https://github.com/nsakowski89/GameCentral/releases/latest). Under **Assets**, choose the **-x64.msi** installer and compare its SHA-256 with **SHA256SUMS.txt**. The installer is unsigned and Windows may display **Unknown publisher**.
2. For a manual upgrade, finish recording or exporting and select **Exit and restore** in the tray first. Run the installer, then open **GameCentral** from Start.
3. Under **Settings → Media tools**, install or reuse the verified FFmpeg tools. Recording requires an NVIDIA GPU with AV1 hardware encoding. Run **Test encoder** before your first session. Get permission before recording other people.

## Share with your own YouTube account

1. Select a finished clip and choose **Share**. Check audio before you proceed. Game only uses a labeled game track. For a recognized reel, **Reel soundtrack** preserves its mix automatically. For older, unrecognized exports, **Mix all audio** can include private conversations.
2. Choose **Prepare & open YouTube**. GameCentral saves a copy in **Videos → GameCentral Shares**. Sign in to YouTube in your browser. Drag the **Drag MP4** button onto the upload page, or paste the copied file path into its file picker.
3. Set the audience and visibility in Studio. For link sharing, choose **Unlisted** there. Finish the upload, check visibility and paste your watch link into GameCentral to remember it. Anyone with the link can reshare it.
4. To use your own Google desktop client for direct uploads instead, see **Library → Shared links → YouTube setup**.

Remove GameCentral under **Windows Settings → Apps → Installed apps**. This repository hosts installers and documentation. The automatic source archives contain only the public documentation.

