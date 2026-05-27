# media_tools

Helpers for:

- locating FFmpeg tools
- building argv arrays for Novus process execution
- normalizing subprocess exit codes

Platform layout:

- `main.nov` is the public loader
- `platforms/linux/common.nov`
- `platforms/darwin/arm64.nov`
- `platforms/windows/common.nov`

Public functions currently used by the CLI:

- `ffmpeg_exe() -> str`
- `ffprobe_exe() -> str`
- `ffplay_exe() -> str`
- `run_args(exe: str, args: []str) -> i32`
- `capture_args(exe: str, args: []str, max_len: i32) -> str`
- `ensure_media_tools() -> i32`

External tools:

- requires `ffmpeg`, `ffprobe`, and `ffplay`
- macOS checks `/opt/homebrew/bin`, `/usr/local/bin`, and `/usr/bin`
- Linux checks `/usr/bin`, `/bin`, and `/usr/local/bin`
- Windows currently expects the tools to be invokable directly
