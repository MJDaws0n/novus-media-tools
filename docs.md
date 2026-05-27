# media_tools

Helpers for:

- locating FFmpeg tools
- building argv arrays for Novus process execution
- normalizing subprocess exit codes

Public functions currently used by the CLI:

- `ffmpeg_exe() -> str`
- `ffprobe_exe() -> str`
- `ffplay_exe() -> str`
- `run_args(exe: str, args: []str) -> i32`
- `capture_args(exe: str, args: []str, max_len: i32) -> str`
- `ensure_media_tools() -> i32`
