---
name: smart-video-trimmer
description: Automates semantic video trimming and compression for events like boss fights or multiplayer wins. Tracks processed clips across runs (max 40 per batch), uses 720p proxies to balance visual clarity and token efficiency, detects single or multiple highlights, preserves custom filenames, scores confidence, classifies quality presets, presents clickable dry-run review tables, and applies GPU-accelerated AV1 compression.
---
# Smart Video Trimmer

This skill automates finding specific events in local video folders, trimming them, and compressing them efficiently using ffmpeg.

## When to Use
- When the user asks to find, trim, or clip specific events in a folder of videos using Antigravity CLI.
- When batch processing gameplay clips to extract highlights.

## Steps

1. **Discovery, Progress Tracking & Batching:**
   - Discover all video files (e.g., `.mp4`, `.mkv`) in the current directory (excluding `./trimmed` and `./.proxies`).
   - Check for a `trim_tracker.json` file in the current directory. If it exists, read it and filter out any source videos already marked as processed (`trimmed` or `skipped`) so each run automatically picks up only the remaining videos.
   - **Batch Limit (Max 40):** Process at most **40 unprocessed videos per run**. If more than 40 unprocessed videos remain, select the first 40 for the current batch and inform the user how many unprocessed videos remain for future runs.

2. **Proxy Generation:**
   - Create a temporary `./.proxies` directory and generate **readable, medium-resolution proxies** for the current batch using `ffmpeg` so the model can clearly read HUD/UI text, boss names, subtitles, audio cues, and visual fidelity (`High`, `Mid`, or `Low`) without wasting tokens on full 4K/60fps sources:
     - **Target Proxy Spec:** 720p max height (preserve aspect ratio, no upscaling), `10` fps, H.264 with reasonable quality (`-cq 28` on NVENC or `-crf 28` on CPU), and mono 64k AAC audio (keep audio so dialogue, voice chat, and sound cues are preserved).
     - **Recommended GPU Command (RTX 5080):**
       `ffmpeg -y -i "<input>" -vf "scale=-2:'min(720,ih)',fps=10" -c:v h264_nvenc -preset p4 -rc vbr -cq 28 -b:v 0 -c:a aac -b:a 64k -ac 1 -movflags +faststart "./.proxies/<basename>_proxy.mp4"`
     - **CPU Fallback (if NVENC fails):**
       `ffmpeg -y -i "<input>" -vf "scale=-2:'min(720,ih)',fps=10" -c:v libx264 -preset fast -crf 28 -c:a aac -b:a 64k -ac 1 -movflags +faststart "./.proxies/<basename>_proxy.mp4"`
     - **Quality Floor:** Never generate proxies below 720p (unless the source itself is lower), never use CRF/CQ above `30`, and do not strip audio (`-an`). If a clip is very long and needs a smaller file size, lower the frame rate slightly (e.g., `fps=5`) instead of degrading resolution or visual clarity.

3. **Event Detection, Scoring & Quality Classification:**
   - Ingest and analyze the proxies to find the start and end timestamps of the requested event. Look for the main event towards the end of the video (e.g., successful boss fights, funny coop moments, some multiplayer win).
   - **Multiple Highlights:** Most videos contain a single highlight, but occasionally (very low chance) one video may contain multiple distinct highlights. If multiple distinct highlights are found in a single video, list each highlight as a separate row/clip with its own timestamps, confidence score, quality tier, and unique output filename.
   - Assign a **Confidence Score (0-100)** for each detected highlight based on how clearly the event boundaries can be identified.
   - Assign a **Quality** tier (`High`, `Mid`, or `Low`) based on visual content:
     - `High`: Visually beautiful showcase moments (graphics showcases, scenic driving, detailed environments, cinematic cutscenes, ray-traced/weather-heavy scenes).
     - `Mid`: Balanced quality and file size (boss fights, intense combat, dark or particle-heavy action where `Low` shows noticeable softness or artifacts).
     - `Low`: Maximum space savings (funny dialogue/Easter eggs, UI/menu clips, casual/general gameplay).

4. **Metadata & Title Generation:**
   - **Preserve User-Given Names:** First check whether the original filename already has a specific, custom user-given name (rare; as opposed to generic/auto-generated capture names from ShadowPlay, OBS, Xbox Game Bar, Steam, etc. like `Desktop 2025.01.10 - ...`, `2025-01-10 12-00-00.mp4`, `Replay_...`). If the video already has a custom user-given name, keep and use that name as the target filename (if multiple highlights come from that same file, append a clean suffix such as `-1`, `-2` or a short highlight label so outputs don't collide).
   - Otherwise, extract the original file's creation date and time using file metadata, identify the game and event (using web search if needed to confirm boss names or game titles based on visual context), and format the target filename strictly as:
     `<gamename>-<video title>-<original date and time>.extension`

5. **Dry Run (Crucial Step):**
   - **Large Batch Review Option (>20 videos):** If the current batch has **more than 20 videos**, ask the user if they would like to save the dry run table to a Markdown (`.md`) file (e.g., `dry_run_review.md` in the current directory) so they can review it later.
   - Present a dry run table to the user (and write it to the `.md` file if requested) showing:
     - **Original Filename** — **Always** format this as a clickable Markdown `file://` link to the absolute path of the original video file (using forward slashes and URL-encoding spaces, e.g., `[clip.mp4](file:///C:/Videos/clip.mp4)`) so the user can quickly open and review it.
     - Proposed New Title
     - Timestamps (Start - End)
     - Confidence Score
     - Quality (`High`, `Mid`, or `Low`)
   - **Action Required:** If any video's Confidence Score is below 60, explicitly ask the user for guidance or manual timestamps for that file.
   - Allow the user to override the proposed timestamps, title, or `Quality` tier, or mark specific videos to skip.
   - Wait for the user's explicit approval before proceeding to the final execution.

6. **Trimming, Compression & Tracker Update:**
   - Create a `trimmed` subdirectory.
   - Execute `ffmpeg` on the **original high-resolution files** (not the proxies) for each approved highlight (including multiple clips from the same source video if applicable) using the system's RTX 5080 GPU with `av1_nvenc` Ultra High Quality (`-tune uhq`) and Adaptive Quantization based on the approved **Quality** column:
     - **Quality = `High` (Native Resolution, `-cq 26`):**
       `ffmpeg -y -ss <start> -to <end> -i "<input>" -c:v av1_nvenc -preset p7 -tune uhq -rc vbr -cq 26 -b:v 0 -spatial_aq 1 -temporal_aq 1 -aq-strength 8 -c:a copy "./trimmed/<new_title>"`
     - **Quality = `Mid` (Balanced 1440p max, `-cq 38`, `-multipass fullres`):**
       `ffmpeg -y -ss <start> -to <end> -i "<input>" -vf "scale=-2:'min(1440,ih)':flags=lanczos" -c:v av1_nvenc -preset p7 -tune uhq -multipass fullres -rc vbr -cq 38 -b:v 0 -spatial_aq 1 -temporal_aq 1 -aq-strength 8 -c:a copy "./trimmed/<new_title>"`
     - **Quality = `Low` (Compact 1080p max, `-cq 42`, `-maxrate 12M`):**
       `ffmpeg -y -ss <start> -to <end> -i "<input>" -vf "scale=-2:'min(1080,ih)':flags=lanczos" -c:v av1_nvenc -preset p7 -tune uhq -rc vbr -cq 42 -b:v 0 -maxrate 12M -bufsize 24M -spatial_aq 1 -temporal_aq 1 -aq-strength 4 -c:a copy "./trimmed/<new_title>"`
   - **Update `trim_tracker.json`:** After each source video is successfully trimmed/compressed (or explicitly marked as skipped by the user), create or update `trim_tracker.json` in the current directory to record the source filename, status (`trimmed` or `skipped`), processed timestamp, and list of generated output clips (`output_file`, `start`, `end`, `quality`). Example structure:
     ```json
     {
       "processed": {
         "original_clip.mp4": {
           "status": "trimmed",
           "processed_at": "2026-12-05T19:00:00",
           "outputs": [
             {
               "output_file": "trimmed/EldenRing-MaleniaKill-2026-12-01_21-15-00.mp4",
               "start": "00:01:10",
               "end": "00:03:45",
               "quality": "Mid"
             }
           ]
         }
       }
     }
     ```
   - Clean up and delete the temporary `./.proxies` directory and all proxy files.

## Gotchas
- Never execute the final trim command without user approval of the dry run.
- Never process more than 40 videos in a single run.
- Only record a video in `trim_tracker.json` after it has actually been trimmed/compressed (or explicitly skipped by the user) — never during the dry run.
- Always make the Original Filename a clickable `file://` link in every dry run table (both in chat and in exported `.md` files).
- Do not over-compress proxies (e.g., 240p/360p, 1 fps, or heavy compression) — overly degraded proxies make HUD text, boss names, subtitles, and visual quality impossible to identify reliably.
