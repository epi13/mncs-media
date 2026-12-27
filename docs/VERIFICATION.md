# Scientific verification

## Native layer (35 declarations, 8/8 suites PASS)

- **pixfmt**: channel counts, alpha flags, backend-code mapping with
  explicit `Unmapped`, all four conversion classes.
- **dims**: zero-lane rejection; in-frame/full-frame crops; OOB,
  past-origin, and empty crops rejected; stretch/fit/fill geometry
  exact (8x6→4x4 fit = 4x3; tall 6x8→4x4 fit = 3x4; fill window
  centered 6x6 at x=1); bad targets rejected.
- **timebase**: NTSC 30000/1001 valid; zero den/num rejected; GCD and
  reduction (24/36→2/3); cross-multiplied equality (24/1 == 48/2);
  48 frames @24fps = exactly 2_000_000 us and back; 30000 NTSC
  frames = 1_001_000_000 us.
- **sniffdesc**: full 8-byte PNG magic recognized; wrong head and
  right-head/wrong-tail rejected; probe builds typed descriptor
  (8x6 RGB, stream 0/backend 0); frame bytes 144/64/16; content
  identity separates digest+len from location.
- **transform**: resize/crop plans compute output descriptors;
  bad source/target routed; RGBA→RGB is DropsAlpha/Dropped,
  identity is Lossless/Preserved.
- **pixels**: gray 4x4→2x2 top-left NN = `[0,32,128,160]`; rgb
  4x4→2x2 = 12 exact bytes; gray crop at (1,1) = `[80,96,144,160]`
  plus origin corner. Vectors are backend-observed fixture bytes
  (see below), not self-generated.
- **limits**: fixture scale accepted with byte count; 100000² lanes
  → `LaneTooLarge` before trust; 64x64 RGBA over 1 KiB budget →
  `OverBytes`; zero dims → `BadDims`; 10 failure codes distinct;
  backend vs modeling failures classified.
- **manifest**: source image admits; derived without parents →
  `EmptyDerivation`; missing content/provenance refused; audio/video
  admit as descriptors but only naming-only manifests are backend
  executable; derived-older-than-parent is stale; published claims
  require a linked receipt.

## Native PNG integration

Run the project entry on the committed corpus and repeat with a
freshly generated directory. The check requires all groups to pass.

- Match 8×6 RGB, 4×4 gray and 4×4 RGBA against ffprobe and ImageMagick decode lengths.
- Verify the full 16-byte gray ramp and 48-byte RGB frame.
- Compare top-left samples `002080a0` with point-filter centers `5070d0f0`.
- Reopen the 2×2 crop at (2,1) and require `402830602840405040605050`.
- Read the exact Title from the metadata fixture and reject both malformed inputs.
- Require version output from both granted processes.

The independent Pillow study passed 17 checks on Linux. Windows Pillow
12.3.0 encoded the RGB and gray 4×4 PNGs differently. Decoded modes,
dimensions, pixels and Title matched. Compare content across platforms.

## What is NOT claimed

No audio/video backend operations (descriptors only); no
orientation normalization; no color management; no streaming
framework (bounded whole-frame path only); no GPU paths; no
perceptual metrics (lossless PNG only, exact bytes); no fuzzing
beyond truncation/magic cases. Recorded as UNKNOWNs in evidence.
