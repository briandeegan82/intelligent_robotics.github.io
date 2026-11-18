---
layout: single
title: "RigVis: A From-Scratch Stereo-Inertial SLAM System in C++17"
date: 2026-11-18
permalink: /library/references/robotics/2026/11/18/rigvis-stereo-inertial-slam-cpp/
categories:
  - library
  - references
tags: [open-source, slam, stereo-vision, vio, imu, eskf, bundle-adjustment, kitti, cpp]
description: "RigVis is an MIT-licensed stereo visual SLAM system with ESKF-based IMU fusion, local bundle adjustment, loop closure and dense mapping, written from scratch in C++17 and evaluated on KITTI sequence 00."
library_type: references
---

**RigVis** (repository: [ekrrems/Stereo-inertial-slam](https://github.com/ekrrems/Stereo-inertial-slam)) is a stereo visual SLAM system with IMU fusion, written from scratch in C++17. It tracks a stereo camera, builds sparse and dense 3D maps, closes loops, fuses IMU data with an error-state Kalman filter (ESKF) and evaluates the resulting trajectory against ground truth. It is MIT-licensed.

---

## Pipeline

Stereo pairs go through ORB feature extraction and stereo matching, then tracking. Keyframes trigger map point fusion, local bundle adjustment, loop closure and dense cloud generation. A separate visual-inertial branch fuses 100 Hz IMU data with the visual motion estimates, and results are exported as maps and trajectories.

---

## How it works

- **Front end:** ORB features with grid bucketing, stereo matching along rectified rows, a constant-velocity motion model, projection search against a covisibility-based local map, and PnP with RANSAC. A fallback tracker against the previous frame handles failures.
- **Back end:** a covisibility graph with map point fusion and culling, plus local bundle adjustment in Ceres using stereo (3-residual) and mono (2-residual) reprojection errors, Huber loss, chi² outlier rejection and octave-dependent sigma.
- **Loop closure:** candidates found by proximity, verified by PnP (at least 60 inliers) and a consistency check, then SE(3) pose graph optimisation, duplicate point fusion and global bundle adjustment. Map points and dense clouds are anchored to keyframes, so they move with the corrections.
- **Visual-inertial fusion:** a robocentric ESKF that uses the IMU frame at the previous camera frame as its reference, so absolute position and heading are not in the state. It has 18 error states (rotation, position, velocity, gyro and accelerometer biases, gravity), propagates the IMU at 100 Hz, uses frame-to-frame visual odometry motion as the measurement and applies chi² gating. Initialisation uses linear visual-inertial alignment over a 2-second window, with a separate path for a static start. It copes with IMU dropouts (up to 1.9 s in the KITTI data) and the IMU-camera time offset.
- **Dense mapping:** OpenCV semi-global matching on keyframes, limited to 1 to 20 m depth and merged on a 10 cm voxel grid. Points are coloured by height or by RGB when the KITTI colour camera is available.

---

## Outputs and evaluation

- Sparse and dense point clouds and camera poses, exported as `map_dense.ply`, `map_sparse.ply` and `map_cameras.ply` for tools such as CloudCompare, MeshLab, Metashape and Blender, plus `keyframes.csv` with positions and angles.
- Per-frame logs in `frame_stats.csv` and `fusion_stats.csv`.
- An evaluation tool (`rigvis_evaluate`) using OXTS GPS/INS ground truth, Umeyama-aligned ATE, KITTI t_rel/r_rel and RPE, with plots.

---

## Results on KITTI

Tested on KITTI raw `2011_10_03_drive_0027` (odometry sequence 00, 4,544 frames over 3.7 km):

| Metric | RigVis | ORB-SLAM2 stereo (paper reference) |
|---|---|---|
| t_rel | 1.20% | 0.70% |
| r_rel | 0.50°/100 m | 0.25°/100 m |
| ATE (RMSE) | 2.81 m | 1.3 m |
| RPE per frame | 0.057 m, 0.100° | n/a |

ATE uses rigid alignment without scale. On this sequence RigVis trails the ORB-SLAM2 reference, so treat it as a readable, hackable implementation rather than a drop-in replacement for the established systems.

---

## Build and run

It needs Eigen 3, OpenCV and Ceres Solver, with CMake 3.30 or newer. Copy `config/rigvis.example.yaml` to `config/rigvis.yaml`, set `dataset_path` (and `imu_path` if you want the IMU), build with CMake and run `rigvis_dataset_runner`. The KITTI data is not included and carries its own licence (CC BY-NC-SA 3.0).

---

## Limits and roadmap

The IMU is currently fused loosely, through visual odometry measurements in the ESKF. Using it as a motion prior for tracking and adding IMU preintegration factors to local bundle adjustment (tightly coupled fusion) is listed as future work, along with bag-of-words loop detection, semantic mapping and Gazebo/PX4 drone simulation with multi-drone map merging. I haven't built or run it myself, so the figures above are the author's reported results.

---

*Source: [ekrrems/Stereo-inertial-slam on GitHub](https://github.com/ekrrems/Stereo-inertial-slam)*
