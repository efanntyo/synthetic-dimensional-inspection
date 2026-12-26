# Synthetic Dimensional Inspection

Original Efanntyo C++17/standard-library Python lab under MIT. Synthetic data only.
Measure a filled rectangular silhouette, convert its pixel-cell extents to millimetres, and check both axes against an explicit tolerance. This is an independent portfolio lab, not factory metrology or historical client work.

![Six verified synthetic raster outcomes](inspection_demo.svg)

[![Tests](https://github.com/efanntyo/synthetic-dimensional-inspection/actions/workflows/tests.yml/badge.svg)](https://github.com/efanntyo/synthetic-dimensional-inspection/actions/workflows/tests.yml)

## Quickstart

Linux, C++17 `g++`, Python 3.11+. No packages, models, GPU, keys or network services:

```sh
git clone https://github.com/efanntyo/synthetic-dimensional-inspection.git
cd synthetic-dimensional-inspection
python3 demo.py
python3 evaluate.py --check
python3 render_demo.py --check
python3 calibration.py --check
python3 render_calibration.py --check
python3 -m unittest discover -s . -v
```

Each command compiles/executes the actual local C++ source. The checks use temporary build/input
storage and reject changed saved evidence. [Sample output](demo-output.json),
[finite evaluation and complete trace](EVALUATION.md), [historical source quickstart](PROFILE_README.md).
Run `python3 evaluate.py --trace` to inspect every case/expected and observed result.

Direct CLI, after building:

```sh
g++ -std=c++17 -Wall -Wextra -Werror -pedantic -O2 inspect.cpp -o /tmp/inspect
/tmp/inspect rectangle.pgm 0.5 2 1.5 0
```

The bundled example returns:

```json
{"x_pixels":4,"y_pixels":3,"x_mm":2,"y_mm":1.5,"within_tolerance":true}
```

Only ASCII PGM P2 rasters with binary samples (maxval 1) with one filled axis-aligned rectangle away from image borders are accepted.
Exit 0: both dimensions inside inclusive tolerance; 1: measured tolerance failure; 2: invalid or
unsupported input with no measurement JSON. Inclusive pixel-cell extents and supplied mm/pixel
are used; arbitrary rotations, camera/perspective/calibration uncertainty and subpixel edges
are unsupported. Exact synthetic zero error is not real-world accuracy evidence.

## Origin and delivery boundary

Code, tests, raster, saved summaries and SVG retain exact committed source bytes. Markdown
command paths are adapted to the standalone root. The original README is retained as
PROFILE_README.md; this README, CI and .gitignore are generated. Root MIT license is retained
byte-for-byte. EXPORT_MANIFEST.json records candidate/license commit, original source hashes,
export hashes and actual generator hash; these are consistency references, not authenticated
provenance or independent execution. Same-author finite evaluation, not historical client work.
[Delivery provenance](DELIVERY.md) records the immutable source and publication changes. The Actions link above shows actual workflow state; a manifest alone does not prove CI success.

The 28 test methods include invalid/truncated rasters, nonrectangular silhouettes, numerical limits, tolerance failures, caller-file preservation and compiled runtime mutants. The finite evaluation executes 459 cases; the separate [pitch study](CALIBRATION.md) executes 12 cases and explains ideal-model sensitivity. These finite same-author checks do not establish physical calibration or general vision accuracy.
