# Label Schema

This document defines class semantics and recommended label usage for the Fall Detection Dataset.

## Class Definitions

| class_label | source_state | is_fall_transition | Meaning |
|---|---|---|---|
| `sitting_to_fall` | sitting | true | Clip starts in sitting posture and includes a fall event transition. |
| `sleeping_to_fall` | sleeping | true | Clip starts in lying/sleeping posture and includes a fall event transition. |
| `standing_to_fall` | standing | true | Clip starts in standing posture and includes a fall event transition. |
| `adl_no_fall` | adl | false | Normal activity clip with no fall event. |

## Recommended Encodings

### 4-class setup
- `adl_no_fall` -> 0
- `sitting_to_fall` -> 1
- `sleeping_to_fall` -> 2
- `standing_to_fall` -> 3

### Binary setup (fall vs no-fall)
- no-fall: `adl_no_fall`
- fall: `sitting_to_fall`, `sleeping_to_fall`, `standing_to_fall`

## Metadata File
Use `metadata/clips_index.csv` as the primary machine-readable index for:
- clip ID
- class label
- source state
- relative video path
- annotation status
- annotation file linkage (`annotation_file`, `annotation_rel_path`)

## Annotation Notes
- Annotations are optional and may be available for only a subset of clips.
- When annotations exist, store them in `annotations/cvat/` and document coverage in `annotations/README.md`.
- Use `annotations/cvat/annotation_manifest.csv` as the source of truth for XML-to-video mapping.
