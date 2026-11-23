---
layout: single
title: "Intrinsic Core: Google's Intrinsic Open-Sources Its Industrial Robotics Runtime"
date: 2026-11-23
permalink: /library/references/robotics/2026/11/23/intrinsic-core-open-source-industrial-robotics/
categories:
  - library
  - references
tags: [open-source, industrial-robotics, ros2, motion-planning, perception, foundationpose, gazebo, machine-tending, intrinsic, google]
description: "Intrinsic, the AI robotics group at Google, has open-sourced Intrinsic Core under Apache 2.0: a local runtime, real-time control framework, motion and grasp planning, 6-DoF perception and simulation, plus an Open Machine Tending Solution reference design."
library_type: references
---

**Intrinsic Core** ([intrinsic-ai/intrinsic-core](https://github.com/intrinsic-ai/intrinsic-core)) is the open-source part of the platform that Intrinsic, the AI robotics group at Google, uses in its own manufacturing deployments. It was [announced at ROSCon 2026 in Toronto on 22 September 2026](https://www.intrinsic.ai/blog/posts/introducing-intrinsic-core) under the Apache 2.0 licence, and it ships with a reference application for CNC machine tending. This post was prompted by a [LinkedIn post from Ilir Aliu](https://www.linkedin.com/posts/ilir-aliu_intrinsic-an-ai-robotics-group-at-google-share-7528472403891359745-wakM/); the details below come from Intrinsic's announcement and the repository README.

Intrinsic started as an Alphabet "Other Bet" in 2021 and [moved into Google in February 2026](https://techcrunch.com/2026/02/25/alphabet-owned-robotics-software-company-intrinsic-joins-google), where it works closely with Google DeepMind.

---

## What is in the repository

The README describes a local runtime, an SDK and a hardware-agnostic real-time control framework, split into modules:

- **intrinsic_runtime:** a containerised k3s environment that manages process lifecycle, event scheduling and application state on local hardware.
- **intrinsic_control (ICON):** real-time motion and hardware coordination, with kinematics, trajectory interpolation and a hardware abstraction layer. The announcement says it can adapt mid-trajectory from sensor feedback and lets you swap arms, grippers and sensors without rewriting drivers.
- **intrinsic_motion_planning:** collision-free Cartesian and C-space paths, including blending of multi-segment paths.
- **intrinsic_perception:** camera and point-cloud interfaces with built-in NVIDIA FoundationPose for 6-DoF pose estimation of 3D parts, which reduces the need for physical fixtures.
- **intrinsic_inference:** a local ML inference engine that serves vision models on edge hardware.
- **intrinsic_sdk, intrinsic_apis, intrinsic_hardware, intrinsic_kinematics:** base interfaces for skills and hardware assets, interface definitions, drivers and manifests for industrial peripherals, and kinematic solvers.

The announcement also lists grasp planning, camera calibration, Gazebo-based simulation services, a native digital twin with asset models, and pre-configured ROS-compatible drivers for supported robots, grippers and 3D cameras. Related repositories include `intrinsic-moveit` (MoveIt 2 integration) and `intrinsic-omts`.

---

## Open Machine Tending Solution (OMTS)

OMTS is an open reference design for AI-enabled CNC machine tending in machine shops. The LinkedIn post describes it as vision-guided and force-aware, loading and unloading a CNC machine end to end. It runs on Intrinsic Core and the Open Robotics Suite, can be customised for FANUC and Universal Robots hardware, and is the first in a planned series of reference solutions. The code is in [intrinsic-ai/intrinsic-omts](https://github.com/intrinsic-ai/intrinsic-omts), also Apache 2.0.

---

## What stays closed

Intrinsic describes separate enterprise offerings: advanced AI models, Intrinsic Flowstate and industrial-grade cloud services. It says solutions built with Core can work with these without code rewrites. The announcement does not give a list of what is excluded from the open-source release, so judge the boundary from the repositories themselves.

---

## Requirements

- Ubuntu 24.04 LTS or 26.04 LTS (the README also lists 22.04 LTS as supported).
- ROS 2 Lyrical Luth.
- A C++20 and Bazel codebase.

The README has no install commands and points to a Getting Started guide in the `developer_resources` folder. Intrinsic says using Core still requires basic robotics proficiency.

---

## Caveats

- **Not an official product.** The README states "This is not an officially supported Google product." Support is through the Intrinsic developer community forum, and contributors must sign a Google CLA. Use of the "Intrinsic" and "Intrinsic Core" names is restricted by `TRADEMARK.md`.
- **FoundationPose licensing.** The README does not say what licence covers NVIDIA FoundationPose. Some third-party write-ups say its upstream licence restricts use to non-commercial research or evaluation. I have not verified that, so check NVIDIA's terms before any commercial deployment.
- **Open questions from the LinkedIn comments.** Readers asked how FoundationPose copes with untextured industrial parts, whether the pose estimator can be swapped, how much work a new robot or gripper takes, and how much OMTS depends on the digital twin versus tuning in a real cell. I haven't found answers in the sources above.
- The LinkedIn post was labelled a brand partnership. I haven't built or run Intrinsic Core myself, so everything here is as reported by Intrinsic.

---

## Getting started

- Code: [github.com/intrinsic-ai/intrinsic-core](https://github.com/intrinsic-ai/intrinsic-core)
- Project page: [intrinsic.ai/intrinsic-core](https://www.intrinsic.ai/intrinsic-core)
- Developer community: [developer.intrinsic.ai](https://developer.intrinsic.ai) and Intrinsic's Discord server

---

*Sources: [Introducing Intrinsic Core](https://www.intrinsic.ai/blog/posts/introducing-intrinsic-core), [intrinsic-ai/intrinsic-core on GitHub](https://github.com/intrinsic-ai/intrinsic-core), [Ilir Aliu on LinkedIn](https://www.linkedin.com/posts/ilir-aliu_intrinsic-an-ai-robotics-group-at-google-share-7528472403891359745-wakM/)*
