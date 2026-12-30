# FFmpeg 9.0.2 for the Xbox 360

This branch, `xenon`, is FFmpeg's release `n9.0.2` with one commit on top: decoders made for the console's processor and graphics chip. It is the FFmpeg inside [Jupiter](https://github.com/GOffrier-DEV/Jupiter) 1.3. The other branches are FFmpeg's own, unchanged.

- **Processor:** MPEG-1, MPEG-2, WMV 7, 8 and 9 and VC-1, with VMX128 vector code and several threads
- **Graphics chip:** H.264 in 8 and 10 bit, fields, and MBAFF; progressive VC-1 and WMV 9 above 1280 x 720. The processor reads the bitstream and writes lists, shaders make the pictures. In FFmpeg it is a hardware device of its own, `libavutil/hwcontext_xenon.c`

## Where things are
- `libavcodec`, `libavutil`: the changes in FFmpeg itself. New files begin with `jx`, `xenon` or `h264_*_rec`
- `xenon`: code for the compiler of the Xbox 360 SDK (vector code, threads, Direct3D). `xenon/gpu` is the H.264 part with its shaders

## Building
FFmpeg's `configure` and `make` alone don't build the `xenon` folder: it needs the Xbox 360 SDK, the rest is built with Clang from RXDK-360. The scripts for all of it, with the options for `configure`, are in [Jupiter's plugin folder](https://github.com/GOffrier-DEV/Jupiter/tree/v1.3/plugins/ffmpeg). Which formats play, how fast, and what doesn't: [CODECS.md](https://github.com/GOffrier-DEV/Jupiter/blob/v1.3/docs/CODECS.md).

## Licence
FFmpeg's files keep their licences. Our additions are GPL-2.0-or-later like Jupiter, except where a file says otherwise, so a build with them is under the GPL.
