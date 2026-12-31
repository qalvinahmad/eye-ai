<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="eye-ai icon"></p>
<h1 align="center">eye-ai</h1>
<p align="center">A local engine for detecting, tracking and understanding people in fixed-camera video.</p>

> Webcam and RTSP input have not been tried with a real camera, and taking or returning items is tested with scenarios only, not recognised from pixels.

## Preview

![eye-ai cover](assets/cover.png)

| | |
|---|---|
| ![Shop video with tracks and pose](assets/previews/preview-1.png) | ![Seat report](assets/previews/preview-2.png) |
| ![People counted in and out](assets/previews/preview-3.png) | ![Zone editor](assets/previews/preview-4.png) |
| ![Case review on a simulated scene](assets/previews/preview-5.png) | ![Studio on a phone](assets/previews/preview-6.png) |

Footage: Intel sample-videos, CC BY 4.0, with faces blurred and overlays added. The POS file is made up and the case review scene is a simulation.

## Features

- In and out counts, length of stay, occupied seats and heatmaps
- Use cases as validated config files
- Blurred session video
- Swappable detectors, trackers and rules

## Stack

Python, ONNX Runtime.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source

The code is in a private repository.

[Watch the demo video](assets/demo.mp4)

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>
