# Fall Detection Dataset (State-to-Fall + ADL)

A video dataset for fall detection containing transition-to-fall clips from three starting states (sitting, sleeping, standing) and a small ADL (no-fall) set.

## Highlights
- 54 total video clips
- 4 classes: 3 fall-transition classes + 1 no-fall class
- Organized for direct machine learning use
- Includes metadata index for reproducibility
- Supports optional CVAT annotations (partial coverage)

## Keywords
fall detection dataset, human activity recognition, ADL, video classification, temporal action detection, computer vision, healthcare AI safety

## Dataset Composition

| Class | Description | Clip Count | Fall Event |
|---|---|---:|---|
| `sitting_to_fall` | Person starts in a sitting posture and transitions into a fall | 16 | Yes |
| `sleeping_to_fall` | Person starts in a lying/sleeping posture and transitions into a fall | 10 | Yes |
| `standing_to_fall` | Person starts standing and transitions into a fall | 22 | Yes |
| `adl_no_fall` | Activities of daily living with no fall event | 6 | No |

**Total clips:** 54

## Repository Structure

```text
FallDetectionDataset/
├── data/
│   ├── adl_no_fall/
│   ├── sitting_to_fall/
│   ├── sleeping_to_fall/
│   └── standing_to_fall/
├── metadata/
│   ├── clips_index.csv
│   └── label_schema.md
├── annotations/
│   ├── cvat/
│   │   ├── annotation_manifest.csv
│   │   └── README.md
│   └── README.md
├── docs/
│   ├── collection_protocol.md
│   └── ethics_and_privacy.md
├── CITATION.cff
├── LICENSE
├── plan.md
└── README.md
```

## Primary Tasks This Dataset Supports
- Multi-class classification of transition type: `sitting_to_fall`, `sleeping_to_fall`, `standing_to_fall`, `adl_no_fall`
- Binary fall vs no-fall classification
- Early fall event detection and temporal modeling (if frame-level labels are available)

## Labels and Metadata
- Clip-level metadata is provided in `metadata/clips_index.csv`.
- Label definitions are documented in `metadata/label_schema.md`.

`clips_index.csv` columns:
- `clip_id`: stable clip identifier
- `relative_path`: path to video inside repository
- `class_label`: one of the four classes
- `source_state`: sitting/sleeping/standing/adl
- `file_extension`: file suffix (`.mp4`)
- `is_fall_transition`: `true` or `false`
- `annotation_status`: `not_provided` or `cvat_xml_available`
- `annotation_file`: annotation file name when available
- `annotation_rel_path`: annotation file path when available

## CVAT Annotations
Yes, include your CVAT annotations in this dataset.

Why this is good:
- Even partial annotation coverage (a subset of clips) is useful for training, benchmarking, and demos.
- It increases dataset research value and transparency.

How to add them:
1. Export annotation files from CVAT.
2. Put them under `annotations/cvat/`.
3. Open `annotations/cvat/annotation_manifest.csv`.
4. If files are new, map each XML to the exact clip in `mapped_video_rel_path`.
5. Set `mapping_status` according to mapping method (auto/manual).

Current annotation coverage in this repository:
- 8 CVAT XML files detected
- inferred class coverage: 6 `standing_to_fall`, 2 `sleeping_to_fall`
- all 8 XML files are mapped to exact video paths in `annotations/cvat/annotation_manifest.csv`
- mapping method: exact frame-count match within inferred class (`mapped_auto_exact_frame_count`)

Important:
- CVAT job-level XML exports may not include the original video filename in the file content.
- `annotation_manifest.csv` is the source of truth for XML-to-video mapping status.
- Mapping was auto-derived and should still be spot-checked once before release tags.

If annotation coverage is partial, explicitly keep it that way in documentation. This is standard practice.

## Suggested Data Split (User-Defined)
Official split files are intentionally not fixed in this repository.

Suggested starting point:
- Train: 70%
- Validation: 15%
- Test: 15%

Recommendation:
- Use stratified splitting by `class_label`.
- If multiple clips belong to the same recording session/person, prefer group-wise splits to reduce leakage.

## Quick Start Example (Python)

```python
from pathlib import Path
import pandas as pd

root = Path(".")
index = pd.read_csv(root / "metadata" / "clips_index.csv")

# Example: get all standing-to-fall video paths
standing = index[index["class_label"] == "standing_to_fall"]
video_paths = [root / p for p in standing["relative_path"].tolist()]
print(f"Standing clips: {len(video_paths)}")
```

## Data Collection and Ethics
- Data collection notes are in `docs/collection_protocol.md`.
- Privacy and responsible-use notes are in `docs/ethics_and_privacy.md`.

Important:
- Faces and full bodies are visible in videos.
- Use responsibly and in compliance with the license and privacy constraints.

## Limitations
- Limited dataset size for deep models without augmentation/pretraining
- Potential class imbalance
- Environment/background diversity may be limited
- Annotation coverage may be partial depending on uploaded CVAT files

## License
This dataset is released under **CC BY-NC 4.0**.

- Human-readable summary: https://creativecommons.org/licenses/by-nc/4.0/
- Legal code: https://creativecommons.org/licenses/by-nc/4.0/legalcode

## Project Team and Attribution
This dataset was created collaboratively by:
- Samruddhi Lakare
- Shreeya Tapaswi
- Vedant Karne
- Yash Vidhate

Repository hosting note:
- This repository is hosted from a single GitHub profile for publication convenience.
- Academic and research attribution should credit all four creators listed above and in `CITATION.cff`.

## Citation
If you use this dataset, please cite it using `CITATION.cff`.

BibTeX example:

```bibtex
@dataset{fall_detection_dataset_2026,
	title   = {Fall Detection Dataset (State-to-Fall + ADL)},
	author  = {Samruddhi Lakare and Shreeya Tapaswi and Vedant Karne and Yash Vidhate},
	year    = {2026},
	version = {1.0.0},
	note    = {CC BY-NC 4.0}
}
```

Plain-text citation example:

Lakare, S., Tapaswi, S., Karne, V., and Vidhate, Y. (2026). Fall Detection Dataset (State-to-Fall + ADL) (Version 1.0.0) [Data set].

## Contributing
Contributions are welcome for:
- Additional clips
- Expanded annotations
- Better metadata and benchmark scripts
