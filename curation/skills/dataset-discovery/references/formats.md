# Dataset formats — identification and reading notes

Library names are common choices; use what is installed. Readers listed must be used read-only.

| Format | Identify by | Typical reader | Notes / risks |
|---|---|---|---|
| CSV / TSV | text; delimiter sniffing | pandas, polars, pyarrow.csv | encoding, quoting, header presence, locale decimal separators; read a sample with explicit dtypes |
| Excel (.xlsx/.xls) | ZIP container (`PK`) for .xlsx | pandas + openpyxl | multiple sheets; merged cells; formulas vs. values; macros in .xlsm (do not execute) |
| Parquet | magic `PAR1` at start/end | pyarrow, polars, pandas | read schema/metadata without loading; row groups enable partial reads |
| Arrow / Feather / IPC | magic `ARROW1` | pyarrow | memory-mappable |
| JSON | text starting `{` or `[` | json, pandas | may be huge single document — stream with ijson if needed |
| JSONL / NDJSON | one JSON object per line | line-by-line, pandas `lines=True`, datasets | schema drift across lines; sample many lines |
| COCO | JSON with `images`, `annotations`, `categories` | pycocotools or json | bbox is `[x, y, width, height]` in absolute pixels; `iscrowd`; category IDs need not be contiguous |
| YOLO | `.txt` per image + `data.yaml`/class list | text parsing | `class cx cy w h` normalized to [0,1]; empty file = no objects; segmentation variants add polygons |
| Pascal VOC | XML per image | xml.etree | bbox `xmin ymin xmax ymax` absolute pixels; `difficult`, `truncated` flags |
| HDF5 (.h5/.hdf5) | magic `\x89HDF\r\n\x1a\n` | h5py | inspect groups/datasets/attrs without reading arrays; chunking affects random-access speed |
| NumPy (.npy/.npz) | magic `\x93NUMPY`; .npz is ZIP | numpy | use `allow_pickle=False`; object arrays require pickle → untrusted risk |
| NetCDF | `CDF` (v3) or HDF5 signature (v4) | xarray, netCDF4 | dimensions, coordinates, CF conventions, units, fill values |
| FITS | text header `SIMPLE  =` | astropy.io.fits | multiple HDUs; header keywords carry WCS and units |
| DICOM | `DICM` at byte offset 128 | pydicom | **contains patient identifiers** — treat as sensitive; pixel spacing, rescale slope/intercept, photometric interpretation |
| Zarr | directory/store with `.zarray`/`.zgroup` (v2) or `zarr.json` (v3) | zarr, xarray | chunked; works with object storage |
| Images (PNG/JPEG/TIFF/WebP) | magic bytes | Pillow, OpenCV, tifffile | EXIF orientation; bit depth (16-bit TIFF); multi-page TIFF; corrupted/truncated files |
| Audio (WAV/FLAC/MP3) | `RIFF…WAVE`, `fLaC`, ID3/frame sync | soundfile, torchaudio, librosa | sample rate, channels, duration distribution |
| Video (MP4/MKV/AVI) | `ftyp` box, EBML | ffprobe, PyAV, decord | variable frame rate; codecs; decoding cost dominates |
| Geospatial (GeoTIFF, Shapefile, GeoJSON, GeoParquet) | TIFF tags / `.shp`+`.dbf` / JSON | rasterio, geopandas | CRS; nodata values; spatial leakage between tiles |
| Point clouds / meshes (PLY, OBJ, LAS) | headers | open3d, trimesh, laspy | units and coordinate frames |
| Graphs (edge lists, GraphML, OGB/PyG formats) | text/XML/binary | networkx, PyG, DGL | directed vs. undirected; node ID mapping; transductive vs. inductive splits |
| Pickle (.pkl/.pt/.ckpt legacy) | `\x80` protocol byte | — | **arbitrary code execution on load**; only load trusted files; prefer `torch.load(weights_only=True)` where supported, or safetensors |
| SQLite | `SQLite format 3\0` | sqlite3 (open read-only via URI `mode=ro`) | inspect `sqlite_master` |
| TFRecord | binary records | tensorflow, tfrecord readers | needs feature spec; no random access |
| WebDataset | `.tar` shards with shared key prefixes | webdataset | streaming-friendly |

## Signals of corruption

Truncated images (decoder errors), zero-length files, NaN/Inf in arrays, inconsistent column counts, mismatched image/label pairs, duplicated IDs.
