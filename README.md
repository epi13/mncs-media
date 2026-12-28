# mncs-media

<!-- MNCS:generated:begin -->
## Project entry

Native MNCS media descriptors, geometry, pixel kernels and bounded PNG operations through explicitly granted ImageMagick and ffprobe processes.

```bash
bin/mncs-media png-integration --no-cache --grant-process image_tool=/usr/bin/magick --grant-process probe_tool=/usr/bin/ffprobe --grant-fs media=tests/fixtures --grant-structured output --step-budget 100000000 -- /usr/bin/magick /usr/bin/ffprobe check
```

Declared capabilities (declarations do not establish execution health):

- `media-operations/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

The library defines descriptors, pixel formats, geometry, timebases,
budgets and failure classes. The Profile 0.19 application owns file
access, validation, codec requests and the integration checks.

## Ownership boundary

| Concern | Owner | Media relationship |
|---|---|---|
| Scalar/byte arithmetic, folds, conversions | Language core/std, `mncs-numerics` | Consumed; never duplicated |
| 8x8 pixel substrate / visual observer | `mncs.core.image` / `vision` (language) | Respected; Media works at media scale, not re-implemented |
| Generic tables/digests | `mncs-data` | Its `image.mncs` is table snapshots, unrelated; no dependency |
| Geometric primitives | `mncs-geometry` | Crop/resize geometry kept integer-explicit in Media; no duplication |
| Codecs, container parsing, resampling bytes | ImageMagick and ffprobe | Explicit process grants in `native/media.json` |
| Persistence, execution, planning, rights | Store / Forge+Fabric / RAVEL / rights-provenance | Not owned; lineage/provenance hooks preserved |
| Pixel formats, dims, timebase, streams, specs, budgets, failures | **`mncs-media`** | Canonical home |

## Current capability (image foundation slice)

- `src/media/pixfmt.mncs` — Gray8/Rgb8/Rgba8 descriptors, backend-code
  mapping (unmapped, never guessed), conversion loss classes.
- `src/media/dims.mncs` — logical dims, crop discipline (OOB/empty
  rejected), exact integer fit/fill/stretch geometry.
- `src/media/timebase.mncs` — rational rates, GCD reduction, exact
  equality, frame/duration conversion (serves future audio/video too).
- `src/media/sniff.mncs` — 8-byte magic sniffing (total, no guessing).
- `src/media/descriptor.mncs` — content vs location vs semantic
  identity, stream descriptors, probe outcomes, frame byte counts.
- `src/media/transform.mncs` — resize/crop/convert plans with explicit
  metadata policy (Preserved/Rewritten/Dropped).
- `src/media/pixels.mncs` — native top-left NN downscale (gray8, rgb)
  and gray crop on bounded tiles, byte-exact.
- `src/media/limits.mncs` — lane/byte budgets checked before trust.
- `src/media/failures.mncs` — 10-code taxonomy with bounded context.

## Running Media

The project entry runs the PNG integration check on Linux. Install Gen-10 on PATH
and provide sibling Stdlib and Test checkouts.
The nine commands in `.mncs/project.json` exercise the application and
35 declarations across eight native suites.
Run `bin/mncs-media dims-suite --format json` on Linux or
`mncs-gen10.exe run-launcher bin/mncs-media dims-suite --format json` on Windows.
The PNG check requires ImageMagick 7 and ffprobe.

Keep both executable arguments aligned with the process grants. Replace
the final `check` with one of the following argument lists.

| Arguments | Result |
|---|---|
| `versions` | Capture both tool versions for the run |
| `probe FILE` | Compare IHDR with ffprobe, verify decoded size and read Title |
| `decode FILE` | Return mode, dimensions, byte count and lowercase pixel hex |
| `resize-nn FILE W H OUT` | Write a center-sampled PNG |
| `crop FILE X Y W H OUT` | Write an in-bounds PNG crop |
| `gen-fixtures` | Generate and round-trip the corpus in an empty directory |

For writes, grant a disposable directory with `--grant-fs media=DIR`.
Inputs and outputs are basenames there. Use fresh output names. The
writer refuses existing names and may leave a partial file on I/O failure.
Transforms strip descriptive metadata. The generator reports byte
lengths for its own encodings. The committed corpus retains independent
Pillow provenance and the original CLI lives in the comparison study
under `mncs-reference-studies/experimental/native-oracles/mncs-media`.

The adapter accepts 8-bit gray, RGB and RGBA PNGs. Each axis is limited
to 4096, each encoded file and raw frame to 256 KiB, each filename to
64 bytes and the directory to 1024 entries. Codec processes receive bytes
on stdin and fixed arguments or validated numeric geometry. Each request
has a 30-second deadline and bounded output. These limits do not isolate
the external decoders or bound their internal allocations. See
[verification](docs/VERIFICATION.md) for the exact comparisons.
