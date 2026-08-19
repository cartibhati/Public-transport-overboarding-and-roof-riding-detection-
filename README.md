# Public Transport Overboarding and Roof-Riding Detection System

This repository implements a production-grade AI-based crowd surveillance system to detect dangerous passenger behaviors, specifically:
1. **Roof-Riding / Train Surfing**: Passengers climbing or riding on top of vehicle roofs.
2. **Door / Footboard Hanging**: Passengers hanging out of doorways or footboards on moving vehicles.

The system uses **YOLOv8-pose** to extract human keypoints, combined with **Shapely** geometry to check for spatial overlaps with danger zones.

---

## Key Features

*   **Multi-Object Tracking (ByteTrack)**: Integrates object tracking to uniquely identify passengers across frames, enabling incident logging instead of frame-by-frame warnings.
*   **Occlusion Bounding Box Fallback**: When human joints (hips/shoulders) are occluded by structures (doors/rooflines), the system automatically falls back to checking the bounding box of the passenger.
*   **Temporal Hysteresis**: Filters out transient noise and brief platform crossings by checking if a passenger remains in the danger zone for a minimum duration threshold (e.g., 10 frames).
*   **Stationary Suppression (Motion-Aware)**: Uses frame-level optical pixel motion calculations to detect if the train is moving. Alerts are suppressed when the train is stationary, preventing false alarms during normal boarding.
*   **Aggregated Reporting**: Generates clean, incident-based CSV reports and plots statistical metrics showing average risk and count per video source.

---

## Directory Structure

*   `code/`: Contains the main Jupyter Notebook (`detector.ipynb`).
*   `input/`: Stores the raw surveillance and test videos (ignored by Git).
*   `outputs/`: Stores the processed result videos (ignored by Git), the consolidated violation CSV report, and the analytics plot.
*   `yolov8n-pose.pt`: YOLO pose weights file (ignored by Git).

---

## Setup & Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/cartibhati/Public-transport-overboarding-and-roof-riding-detection-.git
   cd Public-transport-overboarding-and-roof-riding-detection-
   ```

2. Install dependencies:
   ```bash
   pip install ultralytics shapely opencv-python pandas numpy matplotlib
   ```

3. Run the notebook `code/detector.ipynb` in your Jupyter environment.
