# Nigerian Urban Vehicle Detection

2D bounding-box dataset (`rectanglelabels`) created in **Label Studio** across **10 Nigerian urban road scene images** (`Img_001.jpg`–`Img_010.jpg`), totaling **60 annotated vehicle instances**.

![Annotated Road Scene Overview](https://raw.githubusercontent.com/adedejiperee/data-annotation-projects/main/nigerian-urban-vehicle-detection/samples/IMG_001.png)

*Sample 1 (`Img_001.jpg`, `5968 × 3979`): **3 bounding boxes** (`Cars`: 3), capturing two full passenger vehicles along the roadway and one partially truncated vehicle at the left frame border (`x = 0`) while excluding surrounding buildings, poles, and road markings.*

## Directory Structure

- `annotations/` — Exported Label Studio JSON annotations (`project-2-at-2026-12-16-15-12-f2608469.json`).
- `samples/` — Visual sample exports (`IMG_001.png`, `IMG_002.png`) illustrating bounding-box placement and class coverage.

## Dataset Breakdown

| Label | Category | Count |
| :--- | :--- | ---: |
| `Cars` | Passenger cars, sedans, hatchbacks, and SUVs | 39 |
| `Motorcycle` | Two-wheeled motor vehicles | 6 |
| `Bus` | Commercial buses and minibuses | 5 |
| `Truck` | Heavy-duty trucks and freight vehicles | 5 |
| `Tricycle` | Three-wheeled passenger or commercial vehicles (Keke) | 5 |

## Before & After Annotation Comparison

![Before and After Multi-Lane Highway Annotation](https://raw.githubusercontent.com/adedejiperee/data-annotation-projects/main/nigerian-urban-vehicle-detection/samples/IMG_002.png)

*Sample 2 (`Img_002.jpg`, `4500 × 3000`): Side-by-side comparison showing the raw scene alongside **22 bounding boxes** (`Cars`: 13, `Motorcycle`: 4, `Tricycle`: 3, `Bus`: 2) across foreground and mid-distance carriageways, while leaving distant, low-clarity background traffic unlabelled.*

## Annotation Notes

- **Scope:** Rectangular boxes (`type: "rectanglelabels"`) mark visible vehicles (`Cars`, `Bus`, `Truck`, `Motorcycle`, and `Tricycle`) while leaving non-target elements such as pedestrians, buildings, poles, and road surfaces unlabelled.
- **Boundaries & Occlusion:** Overlapping vehicles were annotated separately, and vehicles cut off by frame edges or partially obstructed were bounded around their visible extent.
- **Scale & Clarity:** Annotations focus on identifiable vehicles across the 10 scenes, with distant or unclear background traffic left unlabelled and annotated box areas starting around `796 px²` (`Img_002.jpg`) upward.

## Schema Example

Each task exports image dimensions (`original_width`, `original_height`) and normalized percentage coordinates (`x`, `y`, `width`, `height`) for manual bounding boxes:

```json
{
  "original_width": 5968,
  "original_height": 3979,
  "image_rotation": 0,
  "value": {
    "x": 47.04,
    "y": 88.17,
    "width": 9.72,
    "height": 6.51,
    "rotation": 0,
    "rectanglelabels": ["Cars"]
  },
  "from_name": "label",
  "to_name": "image",
  "type": "rectanglelabels",
  "origin": "manual"
}
