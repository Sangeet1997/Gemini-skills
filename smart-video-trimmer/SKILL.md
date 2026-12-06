---
name: smart-video-trimmer
description: Automates semantic video trimming and compression for events like boss fights or multiplayer wins. Uses 720p proxies to balance visual clarity and token efficiency, scores confidence, classifies quality presets, generates titles, and applies GPU-accelerated AV1 compression.
---
# Smart Video Trimmer

This skill automates finding specific events in local video folders, trimming them, and compressing them efficiently using ffmpeg.

## When to Use
- When the user asks to find, trim, or clip specific events in a folder of videos using Antigravity CLI.
- When batch processing gameplay clips to extract highlights.

## Steps

1. **Proxy Generation:**
   - Discover all video files (e.g., `.mp4`, `.mkv`) in the current directory.
   - Create a temporary `./.proxies` directory and generate **readable, medium-resolution proxies** using `ffmpeg` so the model can clearly read HUD/UI text, boss names, subtitles, audio cues, and visual fidelity (`High`, `Mid`, or `Low`) without wasting tokens on full 4K/60fps sources:
     - **Target Proxy Spec:** 720p max height (preserve aspect ratio, no upscaling), `10` fps, H.264 with reasonable quality (`-cq 28` on NVENC or `-crf 28` on CPU), and mono 64k AAC audio (keep audio so dialogue, voice chat, and sound cues are preserved).
     - **Recommended GPU Command (RTX 5080):**
       `ffmpeg -y -i "<input>" -vf "scale=-2:'min(720,ih)',fps=10" -c:v h264_nvenc -preset p4 -rc vbr -cq 28 -b:v 0 -c:a aac -b:a 64k -ac 1 -movflags +faststart "./.proxies/<basename>_proxy.mp4"`
     - **CPU Fallback (if NVENC fails):**
       `ffmpeg -y -i "<input>" -vf "scale=-2:'min(720,ih)',fps=10" -c:v libx264 -preset fast -crf 28 -c:a aac -b:a 64k -ac 1 -movflags +faststart "./.proxies/<basename>_proxy.mp4"`
     - **Quality Floor:** Never generate proxies below 720p (unless the source itself is lower), never use CRF/CQ above `30`, and do not strip audio (`-an`). If a clip is very long and needs a smaller file size, lower the frame rate slightly (e.g., `fps=5`) instead of degrading resolution or visual clarity.

2. **Event Detection, Scoring & Quality Classification:**
   - Ingest and analyze the proxies to find the start and end timestamps of the requested event. Look for the main event towards the end of the video (e.g., successful boss fights, funny coop moments, some multiplayer win).
   - Assign a **Confidence Score (0-100)** for each video based on how clearly the event boundaries can be identified.
   - Assign a **Quality** tier (`High`, `Mid`, or `Low`) based on visual content:
     - `High`: Visually beautiful showcase moments (graphics showcases, scenic driving, detailed environments, cinematic cutscenes, ray-traced/weather-heavy scenes).
     - `Mid`: Balanced quality and file size (boss fights, intense combat, dark or particle-heavy action where `Low` shows noticeable softness or artifacts).
     - `Low`: Maximum space savings (funny dialogue/Easter eggs, UI/menu clips, casual/general gameplay).

3. **Metadata & Title Generation:**
   - Extract the original file's creation date and time using file metadata.
   - Identify the game and event. Use web search if needed to confirm boss names or game titles based on visual context.
   - Format the target filename strictly as: `<gamename>-<video title>-<original date and time>.extension`

4. **Dry Run (Crucial Step):**
   - Present a dry run table to the user showing:
     - Original Filename
     - Proposed New Title
     - Timestamps (Start - End)
     - Confidence Score
     - Quality (`High`, `Mid`, or `Low`)
   - **Action Required:** If any video's Confidence Score is below 60, explicitly ask the user for guidance or manual timestamps for that file.
   - Allow the user to override the proposed timestamps, title, or `Quality` tier.
   - Wait for the user's explicit approval before proceeding to the final execution.

5. **Trimming & Compression Execution:**
   - Create a `trimmed` subdirectory.
   - Execute `ffmpeg` on the **original high-resolution files** (not the proxies) using the system's RTX 5080 GPU with `av1_nvenc` Ultra High Quality (`-tune uhq`) and Adaptive Quantization based on the approved **Quality** column:
     - **Quality = `High` (Native Resolution, `-cq 26`):**
       `ffmpeg -y -ss <start> -to <end> -i "<input>" -c:v av1_nvenc -preset p7 -tune uhq -rc vbr -cq 26 -b:v 0 -spatial_aq 1 -temporal_aq 1 -aq-strength 8 -c:a copy "./trimmed/<new_title>"`
     - **Quality = `Mid` (Balanced 1440p max, `-cq 38`, `-multipass fullres`):**
       `ffmpeg -y -ss <start> -to <end> -i "<input>" -vf "scale=-2:'min(1440,ih)':flags=lanczos" -c:v av1_nvenc -preset p7 -tune uhq -multipass fullres -rc vbr -cq 38 -b:v 0 -spatial_aq 1 -temporal_aq 1 -aq-strength 8 -c:a copy "./trimmed/<new_title>"`
     - **Quality = `Low` (Compact 1080p max, `-cq 42`, `-maxrate 12M`):**
       `ffmpeg -y -ss <start> -to <end> -i "<input>" -vf "scale=-2:'min(1080,ih)':flags=lanczos" -c:v av1_nvenc -preset p7 -tune uhq -rc vbr -cq 42 -b:v 0 -maxrate 12M -bufsize 24M -spatial_aq 1 -temporal_aq 1 -aq-strength 4 -c:a copy "./trimmed/<new_title>"`
   - Clean up and delete the temporary `./.proxies` directory and all proxy files.

## Gotchas
- Never execute the final trim command without user approval of the dry run.
- Do not over-compress proxies (e.g., 240p/360p, 1 fps, or heavy compression) — overly degraded proxies make HUD text, boss names, subtitles, and visual quality impossible to identify reliably.
