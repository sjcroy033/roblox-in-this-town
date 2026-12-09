# Windows setup and preflight

Use this checklist before starting a Roblox story short. It supplements the [skill workflow](SKILL.md) and does not replace the toolkit you build in your first session.

## 1. Check command-line dependencies

Open PowerShell and run:

```powershell
python --version
ffmpeg -version
ffprobe -version
```

Python should be 3.10 or newer. If a command is not recognized, install the missing dependency or add its executable directory to PATH, then reopen PowerShell and retry. `py -3 --version` is an alternative if you installed Python with the Windows launcher.

## 2. Check Roblox Studio

- Open a local test place and save a backup before changing it.
- Enable the built-in MCP server in Studio's Assistant settings and connect it to your Claude Code client using the [official Roblox MCP guide](https://create.roblox.com/docs/studio/mcp).
- Ask the connected client to inspect the test place without modifying anything. Continue only if it can see the correct place.
- For the classic-joint poses used by this skill, set `StarterPlayer.AvatarJointUpgrade` to Disabled in Studio as described in the README.

## 3. Run a small end-to-end test

Use an original two-sentence story, one character and one location. Generate or record narration, calculate word timings, stage the action, check still frames and render a short preview before committing to a full video. Keep Studio visible during capture and do not overwrite previously approved outputs.

Inspect the preview with:

```powershell
ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate:format=duration -of json preview.mp4
```

Replace `preview.mp4` with your actual output path. Check that the video is vertical (9:16), audio is present, captions are legible, and narration matches the action. The command checks technical metadata only; manually inspect the video for clipping, flicker and synchronization.

## 4. If something fails

Record the exact command, error message and tool versions. Consult [troubleshooting](references/troubleshooting.md) and [pipeline notes](references/pipeline.md) before changing multiple settings. Never include API keys, access tokens, private asset URLs or personal information in public issue reports.

This checklist is supplementary documentation; it has not been independently tested against every Studio or Claude Code version. Follow the original repository's license and credit the upstream project: [laSenu/roblox-in-this-town](https://github.com/laSenu/roblox-in-this-town).
