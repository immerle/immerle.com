# Streaming that adapts to your network

Date: 2026-10-19
Source: https://immerle.com/blog/adaptive-streaming-quality/

Music should not stop because the train entered a valley. Since v0.0.13, the Immerle app adjusts the streaming quality to the connection you have.

*This post is dated from the release of v0.0.13, on October 19, 2026. It was written in December 2026, from the release history.*

## Adapt to network

The new setting is on by default and applies to each device:

| Network | Highest quality |
| --- | --- |
| Wi-Fi | the quality you chose |
| Mobile data | MP3 at 192 kbps |
| Slow connection or data saver, on the web | Opus at 96 kbps |

It only ever lowers the quality. If you already chose something lighter, nothing changes. When the network changes in the middle of a queue, the next tracks switch and the current one plays on.

## The first play no longer waits

Lowering the quality means converting the file. Until now the server finished the conversion before sending the first second, which is the opposite of what a slow network needs. It now sends the audio while ffmpeg is still working, and keeps the result for next time.

There is one limit: during that first play, jumping ahead waits for the conversion to end, usually a few seconds.

Subsonic clients keep their own bitrate setting and are not affected.
