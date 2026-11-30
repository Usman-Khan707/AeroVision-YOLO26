# AeroVision — Scale-Adaptive Aerial Object Detection & Tracking

**YOLO26n | VisDrone2019 | ByteTrack | ONNX Runtime | PyTorch**

A software-only computer vision project for UAV-based traffic monitoring and aerial perception. AeroVision investigates how small objects can be detected in high-resolution drone imagery while balancing detection accuracy and inference latency. The project combines a compact detector, a calibrated scale-adaptive inference policy, video tracking and portable model export.

[View the executed project notebook](AeroVision.ipynb) · [VisDrone dataset on Kaggle](https://www.kaggle.com/datasets/banuprasadb/visdrone-dataset)

## Project demonstration

![Aerial vehicle detection and ByteTrack tracking preview](assets/aerial-tracking-preview.gif)

[Watch or download the full annotated tracking video (MP4, 720p, 300 frames)](assets/aerial-tracking.mp4) · [View the executed notebook](AeroVision.ipynb)

The animated preview is a shortened excerpt of the original tracking output; the full video is preserved without re-encoding.

## Highlights

- **49.8% relative improvement in small-object AP** (3.33% to 4.99%) over standard 640px inference.
- **45.7% lower mean latency** (41.72 to 22.67 ms) compared with always-tiled inference.
- **49.33 FPS** for vehicle detection, ByteTrack association and visualization on a Tesla T4, excluding video decoding and encoding.
- **15.8% lower CPU inference latency** using ONNX Runtime compared with PyTorch in a single-image benchmark.
- Lightweight YOLO26n detector with **2.39 million parameters**, 5.4 GFLOPs and a 5.43 MB PyTorch checkpoint.

## Problem and approach

Objects in aerial imagery often occupy very few pixels. Resizing the whole image can remove useful details, while processing overlapping crops on every frame increases computational cost. I implemented a scale-and-confidence-based routing heuristic that decides whether an image requires additional tiled inference. All detection strategies use the same trained checkpoint, so the comparison isolates inference strategy rather than model-training differences.

```mermaid
graph TD
    A[Aerial image] --> B[YOLO26n initial inference at 640px]
    B --> C[Estimate object scale and confidence]
    C --> D{Calibrated difficulty threshold}
    D -->|Below threshold| E[Keep initial detections]
    D -->|At or above threshold| F[Overlapping tiled inference]
    F --> G[Map boxes and merge class-wise overlaps]
    E --> H[Final detections]
    G --> H
```

A separate recorded-video pipeline uses YOLO26n and ByteTrack to maintain vehicle identities across frames. ONNX export packages the detector for portable inference.

## Dataset and training

| Setting | Value |
| --- | --- |
| Dataset | VisDrone2019-DET |
| Training images | 2,588 of 6,471 |
| Validation images | 548 |
| Classes | 10 |
| Checkpoint selection / calibration / final comparison | 388 / 40 / 120 images |
| Input size | 640 × 640 |
| Epochs / batch size | 12 / 16 |
| Transfer learning | First 10 layers frozen |
| GPU | NVIDIA Tesla T4 |
| Training duration | Approximately 7 minutes |

![Training curves](assets/training-curves.png)

<details>
<summary>Dataset class distribution and ground-truth annotations</summary>

![Class distribution](assets/class-distribution.png)

![VisDrone ground-truth bounding boxes](assets/dataset-annotations.png)

</details>

## Visual detection results

![YOLO26n detection predictions on aerial validation images](assets/detection-results.png)

<details>
<summary>Per-class detection performance</summary>

![Per-class AP](assets/per-class-ap.png)

</details>

## Experimental results

The following measurements are from the executed notebook, using 120 image-disjoint final comparison samples. AP is COCO-style AP averaged across IoU thresholds 0.50–0.95; AP-small measures small-object detection. Latency is mean GPU processing time for each inference strategy, including its routing and merge operations where applicable.

| Inference strategy | AP | AP50 | AP-small | Mean latency | Estimated image FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Standard 640px | 11.20% | 19.65% | 3.33% | 13.57 ms | 73.68 |
| High-resolution 960px | 14.48% | 24.17% | 5.54% | 14.93 ms | 66.98 |
| Always tiled | 15.21% | 25.94% | 7.27% | 41.72 ms | 23.97 |
| Adaptive inference | 12.45% | 21.37% | 4.99% | 22.67 ms | 44.11 |

![Accuracy and latency comparison](assets/accuracy-latency.png)

Adaptive routing applied tiled inference to only 31.7% of the final images. It improved small-object AP over standard 640px inference while reducing processing cost relative to always-tiled inference. The 960px baseline provided the best tested accuracy–latency compromise, while always-tiled inference delivered the highest AP-small. The comparison identifies suitable operating modes for different computational budgets.

### Qualitative comparison

![Standard and adaptive inference on the same aerial images](assets/detection-strategy-comparison.png)

## Robustness and deployment

I evaluated detection under simulated motion blur, low light and reduced resolution on 32 final comparison images. The adaptive policy improved AP-small over standard inference under each tested perturbation.

![Robustness evaluation](assets/robustness.png)

The ByteTrack demonstration processed 300 recorded video frames. Its measured model, tracking and drawing throughput was 49.33 FPS on the T4 GPU. In a CPU benchmark using one image and 15 timed predictions after warm-up, ONNX Runtime reduced mean prediction latency from 56.26 ms to 47.35 ms. These are software-prototype measurements rather than flight or embedded-device benchmarks.

## Reproducibility

The notebook contains dataset conversion, reproducible partitioning, transfer learning, calibrated routing, COCO evaluation, robustness experiments, tracking, ONNX export and artifact generation. To reproduce it, import `AeroVision.ipynb` into Kaggle, attach the linked VisDrone dataset, enable a GPU and internet access, and run all cells. The notebook writes model weights, metrics, plots, an annotated video and an ONNX model to `AeroVision_results.zip` in Kaggle's working directory. Model weights are generated by the notebook and are not included in this repository. The original saved plots, detection examples and annotated tracking clip from the executed run are included in `assets/`. The GIF is a derived preview. Dataset and source footage retain their respective owners’ terms; this repository does not grant rights to the underlying imagery or video.

The saved run used Ultralytics 8.4.222 and PyTorch 2.11.0+cu130. Timing depends on the runtime, hardware and package versions. Tracking throughput is not a tracking-accuracy metric, and the evaluation uses converted annotations rather than the official VisDrone scoring protocol.

## References and credits

- [VisDrone benchmark](https://github.com/VisDrone/VisDrone-Dataset)
- [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26/)
- [ByteTrack](https://github.com/ifzhang/ByteTrack)
- [COCO evaluation](https://cocodataset.org/#detection-eval)
- [Implementation reference](https://github.com/Meriem-t11y/Robust-Real-Time-Object-Detection-Tracking)
- [Sample aerial video source](https://github.com/1at33/aerial-detection-pipeline) (TEKNOFEST 2025 Aviation AI sample)

## Author

**Muhammad Usman Khan** · [GitHub](https://github.com/Usman-Khan707)
