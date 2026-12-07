# FIVE-VLA: Fast and EffectIVE Autonomous Driving with Recurrent Action Memory

[![arXiv:2609.18623](https://img.shields.io/badge/arXiv-2609.18623-b31b1b.svg)](https://arxiv.org/abs/2609.18623)

> Kemal Oksuz, Alexandru Buburuzan, Yuhan Yao, Puneet K. Dokania
>
> "Fast and EffectIVE Autonomous Driving with Recurrent Action Memory"
>
> *NeurIPS 2026*

FIVE-VLA is a vision-language-action model for autonomous driving. It has around 650M parameters and two main design elements:

- **Efficient Vision Encoder:** FastViTHD maps each 448 x 896 camera image to 98 visual tokens without tiling.
- **Recurrent Action Memory (RAM):** Action tokens from the previous step guide the model's prediction of path and speed waypoints.

In its efficient driving mode, FIVE-VLA predicts the trajectory in a single forward pass without generating text first.
With one camera, FIVE-VLA runs at about 30 fps on an NVIDIA A100. On an NVIDIA T4, it reaches 3.9 fps in BF16 and 14.2 fps in a separate FP16 timing test.

![FIVE-VLA combines camera, text and route inputs with recurrent action memory to predict path and speed waypoints.](assets/vid_overview.webp)

## Open-Loop Trajectory Prediction and Non-Reactive Simulation on the NVIDIA Physical AI AV Dataset

On the **NVIDIA Physical AI AV** test set, we report average displacement error (ADE, in metres) for speed and path waypoints. The at-fault collision rate is the percentage of evaluated frames with an at-fault collision in non-reactive simulation.

| Model | Speed ADE (3 s) | Path ADE (30 m) | At-fault collision rate | Checkpoint |
| --- | ---: | ---: | ---: | --- |
| Single-view (1 camera) | 0.402 | 0.207 | 0.78% | Coming soon |
| Multi-view (4 cameras) | 0.391 | 0.197 | 0.75% | Coming soon |

## Closed-Loop Evaluation on Bench2Drive and Fail2Drive

The same final FIVE-VLA model uses the front camera on both CARLA benchmarks.

| Benchmark | Driving score | Success rate |
| --- | ---: | ---: |
| Bench2Drive (B2D) | 90.95 | 77.27% |
| Fail2Drive (F2D), in-distribution | 86.0 | 83.7% |
| Fail2Drive (F2D), generalisation | 77.5 | 67.0% |

**Closed-loop checkpoint:** Coming soon.

## How to Cite

Please cite the paper if you benefit from our paper or the repository:

```
@inproceedings{
oksuz2026fivevla,
title={{FIVE}-{VLA}: Fast and Effect{IVE} Autonomous Driving with Recurrent Action Memory},
author={Kemal Oksuz and Alexandru Buburuzan and Yuhan Yao and Puneet K. Dokania},
booktitle={The Fortieth Annual Conference on Neural Information Processing Systems},
year={2026},
url={https://openreview.net/forum?id=If7v5t7QMx}
}
```

## Acknowledgements

We gratefully acknowledge Hamza Adnan for his contributions to adapting NAVSIM-style nonreactive simulation, Alexey Zakharov for his thoughtful feedback and constructive suggestions on the manuscript, Anthony Knittel for stimulating technical discussions and valuable exchanges of ideas throughout the project, and Alexander Bartler for data preparation and support. We also thank our other colleagues at Bosch (including FIVE AI) who had direct or indirect support in helping us make faster progress.
