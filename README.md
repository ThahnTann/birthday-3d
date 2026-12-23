<p align="right"><sub>English · <a href="README.vi.md">Tiếng Việt</a></sub></p>

# 3D Birthday Card

A birthday card that opens from a link. The guest unwraps the gift, watches a five-tier cake build itself from tens of
thousands of points of light, then double-taps to break it into photos and a letter.

**[Open the card](https://birthday-3d.demsao.workers.dev/)** · [Full video, 1080p](https://birthday-3d.demsao.workers.dev/demo.mp4)

![The cake builds from light, breaks into photos, then the letter opens](images/demo.avif)

The pictures in this demo are drawn samples, and the card is in Vietnamese.

| | |
| --- | --- |
| ![Photos and wishes drifting among the stars](images/burst.webp) | ![The letter with a photo and a signature](images/letter.webp) |
| Drag to turn, tap a photo to enlarge it | The letter writes itself out |

## How it is made

Plain HTML, CSS and JavaScript with Three.js. The cake, candle, bead strings, snow and sparks are particle systems with
their own shaders. The music is not a recording: Web Audio plays every note, so it lands on the countdown, the
candle and the burst.

## About this repository

It holds the introduction and pictures only. The source code is private. See [LICENSE](LICENSE).
