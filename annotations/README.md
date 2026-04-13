# Annotations (CVAT)

This folder is for optional CVAT annotation exports and mapping metadata.

## Should annotations be included?
Yes. Even if annotations exist for only 5-6 clips, they should be included and clearly documented as partial coverage.

## Recommended Location
Place annotation files in:
- `annotations/cvat/`

## How users know XML -> video mapping
Use `annotations/cvat/annotation_manifest.csv`.

This file tracks:
- annotation file name
- CVAT job ID
- inferred target class
- `mapped_video_rel_path` (the exact dataset video path)
- `mapping_status` (for example: `unmapped`, `mapped_auto_exact_frame_count`, `mapped_manual`)

Current status in this repository:
- 8 XML files are present
- all 8 are mapped in `annotations/cvat/annotation_manifest.csv`
- current mapping status value: `mapped_auto_exact_frame_count`

This approach is important because some CVAT XML exports do not include original video filenames directly in the XML.

## Supported Export Styles (Examples)
- CVAT for video 1.1 (`.xml`)
- COCO (`.json`)
- YOLO/Ultralytics formats

## Naming Recommendation
Use annotation file names that align with source video names whenever possible.

Example:
- Video: `data/standing_to_fall/video_20260216_152051.mp4`
- Annotation: `annotations/cvat/video_20260216_152051.xml`

## Coverage Declaration
Current repository coverage:
- Annotated clips: 8 / 54
- Annotation type: CVAT video tracks (XML export)
- Class subset covered: standing_to_fall and sleeping_to_fall

## Mapping Workflow (Recommended)
1. Verify auto-mapped rows in `annotations/cvat/annotation_manifest.csv`.
2. If any row is incorrect, edit `mapped_video_rel_path` manually.
3. Update `mapping_status` to reflect manual corrections.
4. Keep `metadata/clips_index.csv` aligned with mapping updates.
5. Optionally rename XML files to match video base names for easier maintenance.

## Versioning Tip
When updating annotation versions, keep prior versions in tagged GitHub releases or add a changelog note to preserve reproducibility.
