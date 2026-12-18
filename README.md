# HLS Transcoder

A Node.js script that turns one video file into HLS streams at several qualities, ready for an adaptive video player.

It pairs with [HLS-VideoPlayer](https://github.com/benjorah/HLS-VideoPlayer), which plays streams like the ones this script makes.

## What it does

HLS is the format most video sites use for streaming. The video is cut into short pieces, each piece is saved at several qualities, and a playlist file tells the player where to find them. The player then picks a quality to match the viewer's connection. This is called adaptive bitrate streaming.

Given a video, this script:

1. Reads the video and audio codecs and the audio sample rate from the file.
2. Builds one `ffmpeg` command that encodes every quality in a single pass.
3. Writes the pieces and a playlist for each quality.
4. Writes a master playlist that lists all the qualities.

It makes two full sets, one with 6-second pieces and one with 5-second pieces. The two sets are encoded at the same time, in separate processes. The 5-second set also includes an audio-only stream.

## Qualities

| Name | Resolution | Video bitrate | Audio bitrate | Frame rate |
|---|---|---|---|---|
| 1080p_60 | 1920 x 1080 | 6000k | 192k | 60 |
| 1080p | 1920 x 1080 | 5000k | 192k | 24 |
| 720p | 1280 x 720 | 3200k | 128k | 24 |
| 480p | 854 x 480 | 1600k | 128k | 24 |
| 360p | 640 x 360 | 1100k | 128k | 24 |

To change them, edit the `renditions` list at the top of `index.js`.

## What you need

- Node.js
- `ffprobe` on your PATH. It comes with [ffmpeg](https://ffmpeg.org/download.html). The script uses it to read the file's codecs.

You do not need to install `ffmpeg` yourself for the encoding. The script uses the copy that comes with the `@ffmpeg-installer/ffmpeg` package.

## Run it

```bash
npm install
node . path/to/video.mp4
```

The script also runs `npm install` itself when it starts, so the first step is optional.

## Output

Everything goes into an `hls_assets` folder inside the project:

```
hls_assets/
  master_6sec.m3u8        master playlist for the 6-second set
  master_5sec.m3u8        master playlist for the 5-second set
  segment_6/
    1080p_60/             1080p_60.m3u8 and its .ts pieces
    1080p/
    720p/
    480p/
    360p/
  segment_5/
    (the same five folders)
    audio/                audio-only stream
```

To check the result, play a master playlist with `ffplay`, which also comes with ffmpeg:

```bash
ffplay hls_assets/master_6sec.m3u8
```

## Known limits

- The path to the video must not contain spaces.
- The video needs both a video and an audio track.
- The master playlists always label the streams as H.264 video with AAC audio, even though the script keeps the codecs of the input file. Use H.264/AAC input for a correct playlist.
- There are no automated tests.
