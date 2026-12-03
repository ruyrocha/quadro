# quadro

Video, decoded by you, frame by frame :)

## What?

`quadro` is an H.264 (High profile) decoder written from scratch in Rust, with
no ffmpeg and no external crates. It compiles to WebAssembly and plays `.mp4`
files in a browser tab, with its own MP4 demuxer and a TypeScript player that
uses WebGL to convert YUV to RGB.

The player doubles as an analyzer: pause on any frame and overlay macroblock
types, motion vectors and quantizer values, or step through slices one at a
time.

## Why?

Video decoding is one of the few places where "correct" is defined to the bit
and "fast" is defined to the millisecond. It is a hard, honest test of both.

## Hardcore feature

The whole decoding path, bit-exact:

- The CABAC and CAVLC entropy decoders
- Intra and inter prediction with quarter-pixel motion compensation
- The 4x4 and 8x8 transforms, the deblocking filter, B-frames and weighted
  prediction

Then fast enough for 1080p30 in real time in the browser, with hand-written
WebAssembly SIMD for motion compensation, the transforms and deblocking, and
slice decoding in parallel across Web Workers.

## Verifiable

- Every stream in the JVT conformance suite for the profiles `quadro` claims
  decodes to output identical to the reference YUV shipped with the stream,
  checked by per-frame MD5.
- A 1080p30 High-profile clip plays in Chrome on an ordinary laptop with no
  dropped frames, measured with the browser's own frame counters.
- 48 hours of fuzzing with corrupted streams produces no panics, and the decoder
  recovers at the next IDR frame.

## Scope

About 6 weeks: bitstream and MP4 parsing; entropy decoding; prediction and
transforms; deblocking and B-frames; SIMD and workers; player and analyzer.
