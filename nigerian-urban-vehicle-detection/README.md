# Nigerian Urban Vehicle Detection

A manually annotated 2D object-detection dataset of 10 Nigerian urban road scene images created using Label Studio. The project applies rectangular bounding boxes to identify and classify visible vehicles in Nigerian urban environments, using imagery from Abuja and Lagos.

![Annotated Nigerian Urban Road Scene](https://raw.githubusercontent.com/adedejiperee/data-annotation-projects/main/nigerian-urban-vehicle-detection/samples/IMG_001.png)

## Table of Contents

- [Summary](#summary)
- [Goal](#goal)
- [Project Background](#project-background)
- [Annotation Methodology](#annotation-methodology)
- [Annotation Guidelines](#annotation-guidelines)
- [QA (Quality Assurance)](#qa-quality-assurance)
- [Results](#results)
- [Challenges](#challenges)
- [Conclusion](#conclusion)

---

## Summary

This project documents the manual annotation of Nigerian urban road scenes for vehicle detection. It involved sourcing suitable imagery, identifying visible vehicles, assigning predefined object categories and creating bounding-box annotations using Label Studio.

## Goal

To develop a small, structured vehicle-detection dataset while demonstrating practical skills in image annotation, object identification, class assignment, bounding-box placement and annotation data management.

## Project Background

Urban road imagery provides opportunities to examine and identify different vehicle types within their everyday surroundings. However, working with Nigerian urban scenes presents particular annotation considerations, including dense traffic, overlapping vehicles and variations in vehicle visibility.

This project focuses on imagery from Abuja and Lagos, with the aim of practising object-detection annotation using scenes from Nigerian urban environments rather than relying exclusively on generic international street-scene imagery.

## Annotation Methodology

I independently searched for, sourced and selected 10 images depicting urban road scenes in Abuja and Lagos. The selected images were imported into Label Studio and manually annotated for 2D object detection using the Rectangle Labels (`rectanglelabels`) configuration. Each identifiable target vehicle was assigned one of five predefined categories, with rectangular bounding boxes drawn around its visible extent. The completed annotations were subsequently exported in Label Studio JSON format for documentation and storage.

## Annotation Guidelines

The following guidelines were applied during annotation to maintain consistency across the images:

- **Object identification:** Only identifiable vehicles belonging to the five defined categories were annotated.
- **Bounding-box placement:** Boxes were drawn around the visible extent of individual vehicles.
- **Occlusion:** Partially obscured vehicles were annotated separately where their visible portions remained identifiable.
- **Truncation:** Vehicles partially cut off by image boundaries were annotated using their visible extent.
- **Exclusions:** Pedestrians, buildings, streetlights, road surfaces and other non-target objects were excluded.
- **Ambiguous objects:** Distant or unclear vehicles that could not be reliably identified or classified were left unannotated.

## QA (Quality Assurance)

The completed annotations were reviewed through their visual exports and Label Studio JSON records. The class totals were also cross-checked against the overall annotation count to ensure that the reported category distribution was consistent. The project was manually annotated by a single annotator and did not involve independent second-annotator validation.

## Results

The project produced a dataset of 10 annotated urban road scene images, containing 60 vehicle instances across five categories.

**Vehicle Classification and Annotation Count**

| Vehicle Category | Description | Instances |
|---|---|---:|
| Cars | Passenger cars, sedans, hatchbacks and SUVs | 39 |
| Motorcycles | Two-wheeled motor vehicles | 6 |
| Buses | Commercial buses and minibuses | 5 |
| Trucks | Heavy-duty trucks and freight vehicles | 5 |
| Tricycles | Three-wheeled passenger or commercial vehicles (Keke) | 5 |
| **Total** | **5 categories** | **60** |

**Project Outputs**

- 10 annotated Nigerian urban road scene images.
- 60 manually created bounding-box annotations.
- Five vehicle classification categories.
- Label Studio JSON annotation export (`annotations/project-2-at-2026-12-16-15-12-f2608469.json`).
- Visual annotation samples for inspection (`samples/IMG_001.png`, `samples/IMG_002.png`).

**Before & After Comparison**

![Before and After Urban Road Annotation](https://raw.githubusercontent.com/adedejiperee/data-annotation-projects/main/nigerian-urban-vehicle-detection/samples/IMG_002.png)

## Challenges

Sourcing suitable Nigerian urban road images was challenging, as many available scenes contained densely packed traffic and overlapping vehicles. Another difficulty was deciding which vehicles to annotate, particularly when they were distant, partially obscured or difficult to identify. Drawing accurate bounding boxes around individual vehicles also required careful judgment to avoid including surrounding objects.

## Conclusion

This project provided practical experience in manually annotating urban imagery for object detection. Beyond the annotation itself, it involved sourcing suitable images, defining object categories, applying consistent bounding-box guidelines and managing exported annotation data.

The resulting work demonstrates the application of image annotation techniques to Nigerian urban environments and provides a foundation for further practical projects involving object detection and other annotation tasks.
