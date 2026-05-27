# media_tools

`media_tools` is a small Novus helper library for launching FFmpeg-family tools from Novus code.

## Purpose

- find `ffmpeg`, `ffprobe`, and `ffplay`
- build argv arrays for `process`
- normalize subprocess exit status across platforms

## Import

```novus
import lib/media_tools media_tools;
```

## Functions

- `ffmpeg_exe() -> str`
- `ffprobe_exe() -> str`
- `ffplay_exe() -> str`
- `run_args(exe: str, args: []str) -> i32`
- `capture_args(exe: str, args: []str, max_len: i32) -> str`
- `ensure_media_tools() -> i32`
