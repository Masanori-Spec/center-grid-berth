# CenterGridBerth · v1.0

[配布ZIPをダウンロード](./CenterGridBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Crop a world-file raster without shifting its sample centers. Write explicit GeoTIFF Area/Point and a TFW compatibility output.** Offline, bounded, no reprojection. Japanese: README.ja.md（配布ZIP内: `README.ja.md`）.

A world file's translation is the center of the upper-left sample, whereas standard GeoTIFF area coordinates use the outer corner. Point coordinates identify the sample itself. Half-cell correction must include both affine basis vectors, not simply half the horizontal/vertical scalar pixel size. Rotation, shear, reflection and cropping can otherwise move the raster by a fraction of a pixel. This project produces explicit alternatives with the same sample center geometry and numerically unchanged selected pixels; the user declares which sampling semantics is authentic. No interpolation or resampling in the writer.

## Use
Python 3.10+ and Pillow (tested 13.0.0). Existing installation or ordinary free package is sufficient; no account, internet at runtime, paid API or external image assets. Extract ZIP:

    python3 center_grid_berth.py examples/case01/manifest.json my-review

New directory only. Source untouched; report.json always written for readable bounded input. On candidate:
- area.tif: GeoTIFF with RasterPixelIsArea and outer-corner matrix.
- point.tif: GeoTIFF with RasterPixelIsPoint and sample-center matrix.
- worldfile.tif + worldfile.tfw: same cropped sample values, exact decimal center-referenced six lines; no CRS embedded.
Choose the declared sampling's recommended TIFF, not the alternate simply because another reader displays it. Physical sampling semantics are different even when sample coordinates match. GeoTIFFs have no same-name sidecar, avoiding precedence ambiguity. On hold (exit 2), report only, no candidates.

Optional actual GDAL check (system Python with GDAL and NumPy installed):

    python3 native_check.py examples/case01/manifest.json my-review my-native.json --gdal-python /usr/bin/python3

Use your local GDAL Python executable path, or omit the flag when the current interpreter has osgeo.gdal and NumPy. This verifies output bytes and report against exact regeneration, copies only verified inputs and regenerated outputs to a temporary folder, and runs actual GDAL read-only on all layouts. Receipt must be new. Modified output is held before GDAL load. Forces correct modern Point interpretation (GTIFF_POINT_GEO_IGNORE=FALSE), and compares deliberate legacy setting as a diagnostic. It does not change the user's GDAL settings or verify another application's defaults, survey accuracy, rendering, display resampling or physical sampling correctness.

## Input
Example manifest alongside selected TIFF and TFW/WLD:

    {
      "raster":"input.tif",
      "worldfile":"input.tfw",
      "crop":[1,4,2,8],
      "epsg":32652,
      "sampling":"point",
      "max_world_error":"0.00000001"
    }

Crop [left,top,width,height] in zero-based pixels; null means all. Worldfile six finite decimal lines in A,D,B,E,C,F order; A,D are column direction, B,E row, C,F origin sample center. Explicit already-correct CRS code 4326, 3857 or WGS84 UTM 32601–32660/32701–32760; no CRS inference or reprojection. EPSG:4326 coordinates are longitude,latitude; crop footprint must stay within lon/lat range. Physical sampling area or point is explicitly provided, as worldfile does not encode it. max_world_error is a decimal string in CRS coordinate units, 0–1, maximum permitted component-wise coordinate representation error, not positional accuracy or ground-distance error. Do not infer the intended CRS from numeric magnitudes.

Input restrictions: classic single-image TIFF, 16 MiB max, max 1024×1024, top-left orientation, contiguous samples, unsigned gray 8/16-bit or RGB 8-bit, BlackIsZero or RGB, lossless raw/LZW/Deflate/PackBits, no extra samples/alpha, ICC/color profile, palette, masks, nodata, preexisting GeoTIFF tags or unknown tags. Allowed baseline print/descriptive tags (e.g. DPI, date, description) are not copied; this is a raster geometry/data tool, not metadata-preserving photo editing. No float/scaled/scientific rasters, tiles, multipage, BigTIFF, GCP/warps, projection grids, antimeridian footprint, resampling, external sidecar inference or worldfile approximation forms. Worldfile max 4096 bytes; manifest 128 KiB, simple sibling basenames, decimal lexemes ≤48 chars and exponent ±20, absolute coefficient ≤1e6, origin components ≤1e12, nonsingular matrix. Unsupported data or insufficient tolerance holds rather than erasing existing registration.

## Geometry and tolerance
Let column vector U=(A,D), row V=(B,E) and center translation C0=(C,F). For crop x,y, new center C1=C0+xU+yV. Area outer corner O=C1−(U+V)/2; Point uses C1. Output ModelTransformationTag writes both affine basis vectors and appropriate origin in IEEE binary64; GTRasterTypeGeoKey declares Area=1 or Point=2, CRS code explicit. Worldfile output uses exact decimal C1. We compute exact rational component error from encoded binary64 coefficients, also bound two common floating half-cell-subtraction orders for Point/worldfile conversion. For affine error, outer rectangle extrema follow from its four corners. Candidate only if all three representation bounds are within user tolerance. Actual coordinates are independently checked using reported GDAL geotransform coefficients as exact rational values, not a universal bound on every reader's floating coordinate evaluation. Other library implementations and future operations may introduce additional error. Tolerance 0 may hold non-binary-exact values.

Case01: crop [1,4,2,8], U=(2,.25), V=(.5,-3), C1=(104,188.25), O=(102.75,189.625). Legacy Point ignoring half-cell correction shifts origin component by up to 1.375 coordinate units for this case. Case29 holds with tolerance zero/nonbinary coordinates; case28 singular; case30 prior geotags. All examples are synthetic coordinates, not actual mapped locations.

## Verified
31 CLI inputs: 28 candidates (10 L8, 9 L16, 9 RGB8; 4 EPSG codes), 3 holds. Independent authored source pixel/affine model, Pillow output TIFF tag and decoded sample inspection: 5,475 sample centers, 7,029 channel samples, max encoded tag geometry error about 2.20e-10 coordinate units. 671 additional independent examples: 34,569 centers, 48,603 channel samples, max 2.31e-10. Nine extra invalid/unsupported inputs and two half-cell/crop-shift negative controls. Single-input native verification and modified-worldfile hold tested.

Actual GDAL 3.10.3, 84 output raster datasets: 7,029 original cropped channel samples exactly equal, 5,475 centers and four corners per dataset checked, max error about 4.66e-10 coordinate units, all 84 within calculated bound and user tolerance, correct Area/Point metadata and supplied EPSG (worldfile no CRS). Legacy ignored Point setting yields 28/28 origin shifts (per-case, CRS-dependent coordinate units). QGIS 3.40.6 loads all 84; the three layouts' display-grid sizes/extents and provider block values/masks agreed in all 28 cases (22,314 channel positions including 2,856 nodata). However 57/84 QGIS display dimensions and 72/84 display bounding boxes differ from raw raster dimensions/true affine corner envelope due to its display-grid normalization, so exact unresampled sample claim is for raw GDAL reading only. No actual geographic placement, survey precision, arbitrary GIS compatibility or QGIS visual render certified.

    bash tests/verify_release.sh /absolute/new-proof-dir

Tests use Pillow 13, system GDAL 3.10.3, NumPy, QGIS 3.40.6, ReportLab (overview only). Main code uses Pillow and standard library, no third-party source bundled. Primary references and prior-art distinction: SOURCES.md. Original code, synthetic assets and documentation MIT.
