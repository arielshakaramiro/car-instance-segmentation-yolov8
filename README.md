<div align="center">

<img src="docs/header.svg" width="100%" alt="Car Instance Segmentation: cars, down to the pixel">

<p>
  <a href="https://cdn.jsdelivr.net/gh/arielshakaramiro/car-instance-segmentation-yolov8@8c8e43f3ea243a5d2c8a338e597d09933ffd012d/docs/demo.mp4"><img src="docs/button-demo.svg" height="48" alt="Watch the demo (0:56)"></a>&nbsp;&nbsp;
  <a href="https://colab.research.google.com/github/arielshakaramiro/car-instance-segmentation-yolov8/blob/main/car_instance_segmentation.ipynb"><img src="docs/button-colab.svg" height="48" alt="Open the notebook in Colab"></a>
</p>

[![YOLOv8s-seg](https://img.shields.io/badge/YOLOv8s--seg-000000)](https://docs.ultralytics.com/models/yolov8/)
[![PyTorch](https://img.shields.io/badge/PyTorch-000000?logo=pytorch&logoColor=white)](https://pytorch.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-000000?logo=opencv&logoColor=white)](https://opencv.org)
[![Roboflow](https://img.shields.io/badge/Roboflow-000000?logo=roboflow&logoColor=white)](https://universe.roboflow.com/kitaro/car-detection-hguc8)
[![License: MIT](https://img.shields.io/badge/License-MIT-000000)](LICENSE)

English · [Bahasa Indonesia](README.id.md)

</div>

<br>

https://github.com/user-attachments/assets/487483fa-2709-4219-aff8-b0ee08621a01

<p align="center"><sub>Press play, then unmute for sound. The masks, boxes and scores are the model's own output on public traffic camera footage.</sub></p>

## What it does

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/card-masks.jpg" alt="Four cars outlined with masks and confidence scores">
<h3>Outlines each car</h3>
A separate mask, box and confidence score for every car it detects.
</td>
<td width="50%" valign="top">
<img src="docs/card-count.jpg" alt="Street camera frame with four cars detected">
<h3>Counts cars in a live stream</h3>
Reads a public HLS camera, counts frame by frame, then saves an <code>.mp4</code> and a <code>.json</code> of statistics.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="docs/card-filter.jpg" alt="One car cut out along its mask">
<h3>Filters out lookalikes</h3>
Drops very small boxes, and boxes the mask barely fills, such as many motorbikes with riders.
</td>
<td width="50%" valign="top">
<img src="docs/card-test.jpg" alt="Detections on a held-out image from another street">
<h3>Runs on images it has not seen</h3>
A held-out image from another Yogyakarta camera. The small car at 0.53 is a weak detection.
</td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
    D["Roboflow dataset<br/>201 train, 19 val"] --> T["Fine-tune<br/>YOLOv8s-seg, 30 epochs"]
    T --> M["best.pt"]
    C["Public CCTV<br/>HLS stream"] --> P["Predict per frame<br/>conf 0.62"]
    M --> P
    P --> F["Filter by box area<br/>and mask fill"]
    F --> O["Count, .mp4 and .json"]
```

The model has one class, `car`, so it never learned what a motorbike is. Two checks run on its output:

| Filter | Threshold | Why |
|---|---|---|
| Box area | at least 6,000 px | a car at this camera's distance is larger |
| Mask fill | at least 35% of the box | a car fills its box; a motorbike and rider leave gaps |

They reduce false positives but do not remove them.

## How good it is

Measured on the 19 validation images (158 cars), at 640 px, batch size 32:

| Metric | Box | Mask |
|---|---|---|
| Precision | 0.860 | 0.895 |
| Recall | 0.867 | 0.797 |
| mAP50 | 0.885 | 0.878 |
| mAP50-95 | 0.668 | 0.604 |

The live run saved in the notebook covers 600 frames: 0.7 cars per frame on average, 3 at most, at 23 FPS overall on a Colab A100. These counts have not been checked against a manual count.

## Limits

- **Some motorbikes are still read as cars.** Raising the threshold removes more of them, but also loses real cars. `conf=0.62` is the compromise.
- **Dark cars in strong glare can be missed**, and some masks stop short of the bumper.
- **The dataset is small.** 201 training images cover few body types, angles and lighting conditions, and 19 validation images make the scores above a rough estimate.
- **Playback speed is not real time.** The recording uses a fixed frame rate, whatever the speed of the stream.

<details>
<summary><b>Two attempts to add a motorcycle class, and why they failed</b></summary>

| Training data | Result |
|---|---|
| Vehicle Classification V2, about 3,700 varied images | Good validation scores (car mAP50 0.90, motorcycle 0.85), but no detections at all on the real camera: a domain shift |
| This dataset merged with a small CCTV set | Only 22 motorcycles in total, too few to learn from |

The final version keeps one class and uses the filters above.

</details>

## For developers

<details>
<summary><b>Run it</b></summary>

1. Open the [notebook in Colab](https://colab.research.google.com/github/arielshakaramiro/car-instance-segmentation-yolov8/blob/main/car_instance_segmentation.ipynb) and choose a GPU runtime.
2. Add `ROBOFLOW_API_KEY` to Colab Secrets, or enter it when asked.
3. Run the cells in order. If `car_instance_segmentation/best.pt` is already in your Google Drive, you can skip the training cell and the notebook loads that file.

Weights (`*.pt`) are not in this repository.

</details>

<details>
<summary><b>Use another camera</b></summary>

Change `m3u8_url` in the last code cell to any HLS (`.m3u8`) stream. `MIN_BOX_AREA_PX` was tuned for this camera's distance, so adjust it too.

</details>

<details>
<summary><b>Project layout</b></summary>

| Path | Contents |
|---|---|
| `car_instance_segmentation.ipynb` | dataset, training, inference and live counting |
| `docs/` | demo video and README images |
| `images/` | full-size sample results |

</details>

## License

[MIT](LICENSE) for the code. The [dataset](https://universe.roboflow.com/kitaro/car-detection-hguc8) is listed as CC BY 4.0 on Roboflow. Footage: the public Sugeng Jeroni traffic camera, Yogyakarta.
