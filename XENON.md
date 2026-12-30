# FFmpeg 9.0.2 for the Xbox 360

This branch, `xenon`, is FFmpeg's release `n9.0.2` with a few commits on top: decoders made for the console's processor and graphics chip. It is the FFmpeg inside [Jupiter](https://github.com/GOffrier-DEV/Jupiter) 1.4. The other branches are FFmpeg's own, unchanged.

- **Processor:** MPEG-1, MPEG-2, WMV 7, 8 and 9 and VC-1, with VMX128 vector code and several threads; 8 bit H.264 too large for the graphics chip (more than 8191 macroblocks), with VMX, too slow for smooth playback
- **Graphics chip:** H.264 in 8 and 10 bit, fields, and MBAFF; progressive VC-1 and WMV 9 above 1280 x 720. The processor reads the bitstream and writes lists, shaders make the pictures. In FFmpeg it is a hardware device of its own, `libavutil/hwcontext_xenon.c`

## Where things are
- `libavcodec`, `libavutil`: the changes in FFmpeg itself. New files begin with `jx`, `xenon` or `h264_*_rec`
- `xenon`: code for the compiler of the Xbox 360 SDK (vector code, threads, Direct3D). `xenon/gpu` is the H.264 part with its shaders

## How fast

All results are in frames per second: how many frames the decoder finishes in one second, without showing them. Higher is better. A film needs 24 to 60.

"This branch" is the FFmpeg you are looking at. "Digiex" is [Digiex/FFmpeg-xenon](https://github.com/Digiex/FFmpeg-xenon), another FFmpeg for the Xbox 360, which uses only the processor.

### 1920 x 1080, full speed

This branch runs with the settings Jupiter's player uses. Digiex runs with 6 threads.

| Video format | This branch decodes on | This branch | Digiex | This branch is faster by |
|---|---|---|---|---|
| H.264 | graphics chip | 94.9 | 29.8 | 3.2 times |
| VC-1 | graphics chip | 122.6 | 48.9 | 2.5 times |
| VC-1 | processor | 94.0 | 48.9 | 1.9 times |
| WMV 9 | graphics chip | 123.2 | 50.4 | 2.4 times |
| WMV 9 | processor | 96.1 | 50.4 | 1.9 times |
| WMV 8 | processor | 38.6 | 21.1 | 1.8 times |
| WMV 7 | processor | 40.2 | 31.8 | 1.3 times |
| MPEG-2 | processor | 178.5 | 76.9 | 2.3 times |
| MPEG-2, interlaced | processor | 172.2 | 48.2 | 3.6 times |
| MPEG-1 | processor | 173.6 | 60.6 | 2.9 times |
| H.264, interlaced (MBAFF) | not supported above 720 x 576 | - | 24.3 | only Digiex |

VC-1 and WMV 9 are listed twice because this branch can decode them either way. At this size the player uses the graphics chip.

Interlaced VC-1 is left out of the table because the two projects used completely different clips. This branch reached 67.0 (fields) and 55.6 (interlaced frames), Digiex 12.0 and 15.7.

### 1920 x 1080, one processor thread

This compares the processor code alone, without extra threads or the graphics chip.

| Video format | This branch | Digiex | This branch is faster by |
|---|---|---|---|
| VC-1 | 30.2 | 15.7 | 1.9 times |
| WMV 9 | 30.8 | 16.3 | 1.9 times |
| WMV 8 | 38.5 | 21.1 | 1.8 times |
| WMV 7 | 40.1 | 31.8 | 1.3 times |
| MPEG-2 | 67.8 | 26.6 | 2.5 times |
| MPEG-2, interlaced | 64.8 | 23.5 | 2.8 times |
| MPEG-1 | 68.3 | 27.8 | 2.5 times |

H.264 is missing here because this branch decodes it on the graphics chip. WMV 7 and 8 gain nothing from more threads, in either project.

### 1280 x 720, full speed

| Video format | This branch | Digiex | This branch is faster by |
|---|---|---|---|
| H.264 | 191.4 | 66.3 | 2.9 times |
| WMV 8 | 90.6 | 50.0 | 1.8 times |
| WMV 7 | 94.6 | 75.5 | 1.3 times |
| MPEG-2 | 370.3 | 165.4 | 2.2 times |
| MPEG-1 | 378.9 | 136.6 | 2.8 times |

### Film clips, 1920 x 1080

The tables above use an easy, computer-made clip. Film clips at the bit rates of discs are harder. These are results of this branch only:

| Video format | Bit rate (Mbit/s) | Frames per second |
|---|---|---|
| H.264 | 21 | 74.3 |
| H.264 | 33 | 65.4 |
| VC-1, graphics chip | 20 | 67.6 |
| VC-1, graphics chip | 24 | 64.4 |
| MPEG-2 | 17 | 168.6 |
| MPEG-2 | 73 | 113.6 |

### Formats only Digiex decodes

Digiex's frames per second at 1920 x 1080. The film decoders of this branch have none of these formats.

| Video format | Digiex |
|---|---|
| HEVC, 8 bit | 20.6 |
| HEVC, 10 bit | 15.8 |
| VP9, 8 bit | 35.4 |
| VP9, 10 bit | 25.9 |
| VP8 | 47.7 |
| MPEG-4 Part 2 (DivX, Xvid) | 24.5 |
| MS-MPEG4 version 3 (DivX 3) | 30.8 |
| Theora | 67.8 |
| Flash video | 37.3 |
| Motion JPEG | 17.4 |

### How it was measured

- **Clips:** 96 frames of FFmpeg's Mandelbrot zoom, following Digiex's published recipe. They are not the same files. Ours have about 6 Mbit/s at 1920 x 1080; Digiex gives 1 to 5.
- **Digiex's numbers** are copied from the table of 18 December 2026 in that project's `xsdk/README.md`. We did not measure them again, and they come from another console.
- **Our numbers** are from 30 December 2026. At full speed each is the middle one of three runs, with one thread it is a single run.
- **Timing:** the compressed video is already in memory. The clock runs from the first packet until the last frame is finished, on the graphics chip too.
- **Correctness:** the clips in the comparison tables gave exactly the same output on the console as on a PC.

## Building
FFmpeg's `configure` and `make` alone don't build the `xenon` folder: it needs the Xbox 360 SDK, the rest is built with Clang from RXDK-360. The scripts for all of it, with the options for `configure`, are in [Jupiter's plugin folder](https://github.com/GOffrier-DEV/Jupiter/tree/v1.3/plugins/ffmpeg). Which formats play, how fast, and what doesn't: [CODECS.md](https://github.com/GOffrier-DEV/Jupiter/blob/v1.3/docs/CODECS.md).

## Licence
FFmpeg's files keep their licences. Our additions are GPL-2.0-or-later like Jupiter, except where a file says otherwise, so a build with them is under the GPL.
