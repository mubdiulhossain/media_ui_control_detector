# Video Player Control Detection

A YOLO training pipeline, built from scratch, for detecting streaming media control panels (play/pause, next/previous, seek bar, fullscreen, and more) on desktop, Android, and Apple devices. The resulting model tells the company's central application where each icon sits on screen, which makes it possible to trigger specific controls from a hardware remote.

> **Note:** This is a case study of a professional project. The source code, data, trained models, and detailed results are proprietary and are not included here. This repository describes the component and how it was built. Further details can be discussed on request.

<p align="center">
  <img src="assets/mid_portrait.jpeg" alt="Detection preview, portrait" height="400">
  <img src="assets/mid_full_screen.jpeg" alt="Detection preview, full screen" height="400">
</p>
<p align="center">
  <em>Example detections on portrait (top) and fullscreen landscape (bottom). The model detects 14 control classes; some unlabeled icons are outside of the project scope.</em>
</p>

## Overview

Applications that interact with video players usually depend on per-platform integrations or brittle UI selectors. This project takes a different approach: find the controls visually, the way a person would, and act on them. The model is **inference Live**

The trained models were delivered to the company and integrated into its own application and devices, where they form one part of the larger product.

---

## Pipeline architecture

```mermaid
flowchart LR
    A[Automated data collection] --> B[Curation and auditing]
    B --> C[Training]
    C --> D[Export]
    D --> E[Live inference testing]
    D --> F[Delivery to company app]
    E -.feedback.-> A
    E -.feedback.-> B
```

The pipeline has five stages. Problems found in later stages feed back into earlier ones, so the data improves along with the models.

---

## 1. Data collection
 
Screenshots of video players were collected automatically and annotated with the position of every visible control. A custom made media collection system was programmed to collect UI data from various sources. Each screenshot was checked against the on-screen state before it was kept.
 
- **Devices:** desktop, Android (phone, tablet), and Apple (iPhone, iPad)
- **Size:** 4,000+ annotated images so far. more to be collected and added.
- **States covered:** playing and paused, muted and unmuted, controls visible and hidden, standard and fullscreen layouts, light and dark theme

## 2. Curation and auditing

- A GUI based data curation and auditing tool is created to visually check and audit the images and their annotations
- This tool is used to fix bounding box imperfections, missing or wrong labels.
- Integrity checks stop the pipeline if the data and manifest disagree.
- Visual audits of sample images and boxes gate every new collection route before bulk collection.

## 3. Training

- Object detection with **YOLO** (Ultralytics, PyTorch), trained as specialized models. It can detect icons, buttons, and seek bar (progress bar and playhead)
- **Detected classes (14):** play, pause, volume, fullscreen, previous, next, like, dislike, seek backward, seek forward, captions, skip ad, progress bar, playhead.
- The model was trained from scratch with all the collected data. Split into training and validation set. Both covering all kind of states and devices, so the models generalize across layouts, themes, and surrounding UI.
- Reproducible runs: each run is identified by a hash of the dataset snapshot and the training recipe, so any result can be traced back to its exact inputs. This allowed for a scalable training pipeline where more data and platform can be added..

### Results

Validation performance, averaged across all platforms and devices:

- **mAP50:** 0.98
- **mAP50-95:** 0.90

## 4. Export

Models are exported to **ONNX** (GPU, float32, float16) and **TFLite** (CPU, flaot16, int8) to support different hardware targets.

## 5. Inference testing

Because production integration took place inside the company's app, a standalone live-inference application was built to test the models under real conditions before delivery.

- Runs on live **desktop** capture, **Android** (ADB/scrcpy), **iPad** (AirPlay mirroring), and recorded video.
- Runs the model with either CPU and GPU backends and separate capture and inference frame rates.
- Draws numbered detections in a preview window and maps them to keyboard actions, to check that detected controls can drive real playback.
- Measures end-to-end latency per frame, to confirm the models are fast enough for interactive use.

Findings from this stage (missed detections, false positives, device-specific failures) feed back into data collection and curation.

---

## Challenges and solutions

- **Silent bad labels.** Some captures looked fine, but their icons were not rendered correctly or had low contrast. Pixel-level checks now reject these samples instead of letting them become noisy labels.
- **Over-broad selectors.** A visual audit showed that one selector was labeling an unrelated control. It was replaced with exact selectors, and the audit step was made mandatory.
- **Evaluation leakage.** Near-duplicate frames from one video can inflate validation scores, so source-aware splits are part of curation.
- **Cross-device differences.** Phones, tablets, and desktops render the same player very differently, so each is treated as a separate visual domain in both data and testing.

---

## Tech stack

Python · PyTorch · Ultralytics YOLO · ONNX Runtime (CUDA) · TFLite · OpenCV · PyQt5 · ADB / scrcpy · Browser and Mobile automation · Git
