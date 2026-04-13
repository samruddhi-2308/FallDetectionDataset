# CVAT Annotation Files

This folder stores CVAT exports and the mapping manifest.

## Files in this folder
- XML exports: `*.xml`
- Mapping manifest: `annotation_manifest.csv`

## Why the manifest is required
Some CVAT job XML exports do not embed the original source video filename. In those cases, XML filename alone is not enough to determine the exact video mapping.

`annotation_manifest.csv` solves this by storing:
- `annotation_file`
- `cvat_job_id`
- `inferred_target_class`
- `mapped_video_rel_path`
- `mapping_status`

## Current coverage
- 8 annotation XML files
- inferred classes:
  - 6 for `standing_to_fall`
  - 2 for `sleeping_to_fall`
- exact video mapping is filled in `annotation_manifest.csv`
- mapping status currently uses `mapped_auto_exact_frame_count`

## Maintainer workflow
1. Review source video mapping for each XML in `annotation_manifest.csv`.
2. If needed, correct `mapped_video_rel_path` manually.
3. Keep `mapping_status` synchronized with correction method.
4. Optional: rename XML files to match source video basename for long-term clarity.
