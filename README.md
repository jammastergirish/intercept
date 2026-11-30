# Intercept

**Record everything going in and out of your Mac.** One button. Tick any
combination of **Screen**, **Audio** and **Camera**, and Intercept records them
into a single file. Turn on **Transcribe** and you also get a transcript with
speakers.

- **Screen** records the display at native resolution, 30 fps (HEVC).
  **Displays: Main / All** appears when more than one display is connected:
  the display with the menu bar, or every distinct display side by side, laid
  out like System Settings › Displays. Mirrored displays are skipped.
- **Audio** records a **microphone** (the system default, one you pick, or
  none) and/or **Mac sound** (everything the Mac plays). They're mixed into one
  track, so any player hears both sides of a call.
- **Camera** records the camera you pick (built-in, external, or iPhone via
  Continuity Camera). With Screen it sits in a box in the bottom-right corner;
  on its own it fills the frame.
- **Transcribe** (under Audio) sends the recording's sound to ElevenLabs
  Scribe v2 when you stop, and saves a transcript with speakers next to it as
  `<name>.transcript.json`. Add your own ElevenLabs API key with **Add key…**;
  it's kept in the Keychain.

Anything with Screen or Camera saves an `.mp4`; Audio alone saves an `.m4a`
(AAC, 48 kHz stereo). Files are named `Intercept <date> at <time>` and go to
`~/Documents/Intercept` unless you pick another folder.

**Recordings list.** Newest first, with length and size. Double-click a name to
rename the file (its transcript follows). Hover a row for Show in Finder, Open,
Transcript and Trash. The transcript button opens the transcript, or makes one
for a recording that doesn't have one yet.

**Transcript window.** Each turn is tinted in its speaker's colour, with a
timestamp. Double-click a speaker to give them a real name; it applies to every
line they spoke. Copy the whole thing as text, or transcribe again.

A regular app (Dock and Cmd-Tab) with a menu-bar icon, styled to match One Tap
Transcribe. **⇧⌘R** starts and stops recording while the window is focused.

## Privacy

Recordings are ordinary files on your Mac. Intercept has no accounts, analytics
or servers of its own. The only thing that ever leaves your Mac is a
recording's sound, sent to ElevenLabs, and only when you've turned on Transcribe
or asked for a transcript, using your own API key.

## Requirements

- macOS 26 or later, Apple Silicon.

## Permissions

Intercept asks only for what you've ticked:

1. **Microphone**: when Audio is ticked with a microphone chosen.
2. **Camera**: when Camera is ticked.
3. **Screen Recording**: when Screen is ticked. macOS only applies this one after
   the app restarts, so press **Relaunch** after you allow it.
4. **System audio**: to record Mac sound. macOS asks the first time.

The main window lists the first three, with **Grant** buttons.

## Build from source

```bash
./build_app.sh release install   # build, sign, copy to /Applications, launch
./build_app.sh release run       # build and launch from ./build
```

Intercept shares its "Graphite & Ember" theme, components and build scripts with
One Tap Transcribe through the
[GraphiteEmber](https://github.com/jammastergirish/GraphiteEmber) package, which
SwiftPM fetches. `build_app.sh`, `make_dmg.sh` and `release.sh` here are links to
`run_shared_script.sh`, which runs the matching script from the package's
`Scripts/` folder; this app's name and bundle ID live in `app.conf`.

Signing uses the local self-signed identity that the package's
`Scripts/setup_signing.sh` creates (the same one One Tap
Transcribe uses) if it exists, so rebuilds keep their permissions. Otherwise
the script signs ad-hoc.

### Public release (signed + notarized)

```bash
SIGN_ID="Developer ID Application: Your Name (TEAMID)" NOTARY_PROFILE="OneTapNotary" ./release.sh
```

This signs with Developer ID and the Hardened Runtime, builds
`build/Intercept-<version>.dmg` (plus a version-less `Intercept.dmg`), has Apple
notarize it, and staples the ticket so it opens without Gatekeeper warnings.

## How it works

Sound comes straight from Core Audio: a process tap records everything the Mac
plays, and the audio engine records the chosen microphone. The screen comes from
ScreenCaptureKit and the camera from AVCaptureSession. Everything is stamped
with the same host clock, and Intercept writes it into a temporary `.mov` with
one video track and a lossless audio track per sound source. When you stop, it copies the video into the final file
without re-encoding and mixes the two audio tracks into one AAC track. If the
mixing step fails, Intercept keeps the un-mixed `.mov` so nothing is lost.

**Following the real sample rate.** During a video call, the app's echo
cancellation can make macOS deliver the Mac's sound at a lower rate (24 kHz has
been seen) while still declaring 48 kHz. Intercept counts the samples that
actually arrive against the clock, and if that disagrees with the declared rate
for a second it switches to the real rate, so the other side of a Meet or Zoom
call doesn't come out sped-up and chopped. A format change macOS announces is
picked up directly.

**Crash safety.** The temporary file is written in 10-second fragments, so if
the app crashes, is force-quit or the Mac loses power, everything up to the last
10-second mark still plays. Next time Intercept opens, it finishes any leftover
temporary file into `<name> (recovered).mp4` (or `.m4a`) and says so in the
window. It ignores temporary files written to in the last minute, in case another
copy of the app is still recording them.

**Locking and the display turning off.** Recording never stops on its own.
While recording, Intercept keeps the Mac from going to sleep when idle (the
display may still turn off). Sound keeps recording through a locked screen and a
dark display, because it doesn't depend on the screen. When macOS turns the
display off, the video holds its last picture and Intercept reconnects the
screen into the same file as soon as the display is back. Closing the lid or
choosing Sleep still sleeps the whole Mac; recording carries on in the same file
afterwards, with silence for the gap. Stopping from macOS's own screen-recording
menu ends the recording.

With **All** displays, or with the camera, a 30 fps timer pastes the newest
frame from each display (and the camera) onto a single canvas, capped at
7680×4320 so the hardware encoder can handle it.

**Transcription.** When a recording stops, Intercept copies just its sound into
an `.m4a` (for video recordings) and uploads it to ElevenLabs'
`v1/speech-to-text` with `scribe_v2`, speaker detection and filler words
removed, falling back once to `scribe_v1`. Words are grouped into turns when
the speaker changes or after a pause. Speaker names you type are kept in the
same JSON file and survive transcribing again.

### Developer self-test

```bash
# what to record: words joined with "+": screen, audio, camera, all (displays),
# nomic, nosound; e.g. "screen+audio+camera" or "camera+audio+nomic"
open -n /Applications/Intercept.app --args --selftest screen+audio 5 /tmp/test.mp4
cat /tmp/test.mp4.txt
# drive the real app: start, wait N seconds, stop (add --with-transcribe for
# an audio recording that's transcribed afterwards)
open -n /Applications/Intercept.app --args --apptest 20 /tmp/apptest
# transcribe a file with the saved key; summary in <file>.scribe.txt
open -n /Applications/Intercept.app --args --transcribe /tmp/test.m4a
# finish leftover temporary capture files in a folder
/Applications/Intercept.app/Contents/MacOS/Intercept --recover ~/Documents/Intercept
```
