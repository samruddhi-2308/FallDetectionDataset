# Collection Protocol

This document describes the high-level collection setup used to capture this dataset.

## Purpose
Collect posture-to-fall transition videos from multiple initial states and include a small no-fall ADL set for contrast.

## Capture Setup
- Camera: single consumer mobile camera recording video clips
- Modality: RGB video
- Typical perspective: indoor fixed-view framing of full body
- File format: `.mp4`

## Scenario Types
- `sitting_to_fall`
- `sleeping_to_fall`
- `standing_to_fall`
- `adl_no_fall`

## Clip Definition
Each clip is intended to represent one primary event pattern:
- Fall-transition clips: initial state followed by fall event
- ADL clips: no fall event

## Quality and Consistency Notes
- Keep actor visible in frame for most of each clip.
- Avoid heavy camera motion during recording where possible.
- Preserve original files and avoid destructive re-encoding.

## Recommended Future Metadata Extensions
For future versions, consider adding:
- clip duration (seconds)
- FPS
- resolution
- recording environment tags
- occlusion score
