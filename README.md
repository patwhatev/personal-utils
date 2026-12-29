# personal-utils

## video/

- `dl-video <url>`: download a video into `~/Documents/Movies` as a QuickTime-friendly H.264 MP4, with audio/video sync fixed.
- `dl-vj-bulk [<url>... | <file-of-urls>]`: download a batch of clips, asking for each one's start/end times up front. With no arguments, paste a list.

Both names run the same script (`dl-vj-bulk` is a symlink to `dl-video`). It needs zsh, `yt-dlp`, `ffmpeg`, `jq` and `curl`. Options such as `DL_VIDEO_HEIGHT` and `DL_VIDEO_CRF` are described in the script's comments.

Install by symlinking both into a directory on your `PATH`, from the repo root:

```sh
mkdir -p ~/.local/bin
ln -sfn "$PWD/video/dl-video" ~/.local/bin/dl-video
ln -sfn "$PWD/video/dl-vj-bulk" ~/.local/bin/dl-vj-bulk
```
