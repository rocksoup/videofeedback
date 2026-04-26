---
name: screen-recording
description: Analyze a screen recording to understand UI interactions, bugs, and desired changes. Use when the user provides a .mov or .mp4 file showing UI behavior that's hard to describe in text. Extracts key frames via FFmpeg and reads them directly into context for visual analysis.
metadata:
  version: 1.0.0
---

# screen-recording — UI Interaction Analysis

Use this skill when the user shares a screen recording to communicate a visual bug, interaction behavior, or desired change that's difficult to describe in text.

## Invocation

```
/screen-recording path/to/recording.mov
/screen-recording path/to/recording.mov "focus on the hover state at 0:08"
```

The first argument is the video path. The optional second argument is a focus hint — orient the analysis toward that moment or behavior.

## Step 1: Parse arguments and prompt for focus hint

Parse the invocation arguments:

- **Argument 1**: path to the video file (required)
- **Argument 2**: focus hint describing what to look for (optional)

If no focus hint was provided, use `AskUserQuestion` to ask before proceeding:

> "What should I focus on? (e.g. 'the hover state at 0:08', 'why the modal flickers', or just 'general overview')"

A focus hint of "general overview" is valid — skip the prompt only if the second argument was explicitly provided.

## Step 2: Check FFmpeg

```bash
which ffmpeg
```

If not installed, stop and instruct the user to run `brew install ffmpeg`, then re-invoke.

## Step 3: Get video info

```bash
ffprobe -v error \
  -show_entries format=duration \
  -of default=noprint_wrappers=1:nokey=1 \
  "PATH_TO_VIDEO"
```

If duration > 180 seconds (3 minutes), warn the user and suggest trimming to the relevant segment using QuickTime's trim tool (Edit → Trim). Short, focused clips produce much better analysis.

## Step 4: Create temp directory

Use a project-local directory so frames stay within the repo context and don't scatter into the user's system temp:

```bash
TMPDIR="$(git rev-parse --show-toplevel)/screen-recordings/$(date +%s)"
mkdir -p "$TMPDIR"
echo "$TMPDIR"
```

Record the TMPDIR path — you'll need it throughout this skill.

## Step 5: Extract key frames

Run scene-detection extraction first. The 0.1 threshold is calibrated for UI work — standard film examples online use 0.3–0.4, which is far too insensitive for subtle UI state changes (hover effects, modals opening, spinners appearing).

```bash
ffmpeg -i "PATH_TO_VIDEO" \
  -vf "select=gt(scene\,0.1),scale=1280:-1" \
  -fps_mode vfr -frames:v 10 \
  "$TMPDIR/frame_%03d.png" 2>&1
```

Note: omit `drawtext` timestamp overlay — the `drawtext` filter requires libfreetype which is not compiled into the Homebrew FFmpeg build. Frames are numbered sequentially instead; correlate to timestamps using the video duration and frame count.

Count extracted frames:

```bash
ls "$TMPDIR"/frame_*.png 2>/dev/null | wc -l
```

**If fewer than 3 frames were extracted** (the recording is too visually static for scene detection to fire), fall back to uniform 1fps sampling:

```bash
ffmpeg -i "PATH_TO_VIDEO" \
  -vf "fps=1,scale=1280:-1" \
  -frames:v 10 \
  "$TMPDIR/frame_%03d.png" 2>&1
```

## Step 6: Generate contact sheet

Creates one overview image tiling all frames as a quick sequence summary:

```bash
ffmpeg -i "PATH_TO_VIDEO" \
  -vf "fps=1,scale=320:-1,tile=5x4" \
  -frames:v 1 -q:v 2 \
  "$TMPDIR/overview.jpg" 2>&1
```

## Step 7: Read all frames into context

Get the sorted list of extracted frames:

```bash
ls "$TMPDIR"/frame_*.png | sort
```

Read the contact sheet first, then each frame in order using the `Read` tool. For example, if 5 frames were extracted:

```
Read("$TMPDIR/overview.jpg")
Read("$TMPDIR/frame_001.png")
Read("$TMPDIR/frame_002.png")
Read("$TMPDIR/frame_003.png")
Read("$TMPDIR/frame_004.png")
Read("$TMPDIR/frame_005.png")
```

Read every file that was extracted — do not skip any.

## Step 8: Analyze

After reading all images:

1. Describe the complete interaction sequence — starting UI state, what changes, end state
2. Reference specific frames and their burned-in timestamps when calling out moments
3. If a focus hint was provided, anchor the analysis to that moment
4. Ask the user what specifically they want changed or what looks wrong

## Cleanup

After the session, remind the user that temp files are at `[TMPDIR]` and can be removed:

```bash
rm -rf "$TMPDIR"
```

---

## Technical notes

- **Retina scaling**: macOS Retina recordings are 2× logical resolution (a nominal 1080p display records at 3840×2160). The `scale=1280:-1` filter corrects this automatically.
- **Formats**: `.mov` and `.mp4` from macOS screen recordings work with no conversion needed.
- **Scene threshold**: 0.1 is the right value for UI work. Do not increase it — you'll miss transitions.
- **Contact sheet thumbnails**: 320px per cell is the minimum for UI text to remain legible. The 5×4 grid fits recordings up to 20 seconds at 1fps.
