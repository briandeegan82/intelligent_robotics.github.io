---
layout: single
title: "A Control Theory Learning Path: PID, LQR, MPC"
date: 2026-12-11
permalink: /library/courses/robotics/2026/12/11/control-theory-learning-path-pid-lqr-mpc/
categories:
  - library
  - courses
tags: [control-theory, pid, lqr, mpc, python-control, drake, underactuated-robotics, courses]
description: "Akshet Patel's suggested order for learning control for robots: Brian Douglas's lectures, python-control, MIT's Underactuated Robotics and Drake, then PID and LQR on real hardware."
library_type: courses
---

[Akshet Patel](https://uk.linkedin.com/in/akshetpatel) argues that most control reading lists teach every controller, while **real robots mostly run three: PID, LQR and, increasingly, MPC**. He points to the [awesome-control-theory](https://github.com/A-make/awesome-control-theory) list, which runs from PID to robust control, and notes that its breadth leaves a newcomer with no obvious place to start. This is the order he suggests.

---

## The order

1. **[Control System Lectures: Brian Douglas](https://www.youtube.com/user/ControlLectures/playlists)**  
   Intuition first, maths second.

2. **[python-control](https://python-control.readthedocs.io/)**  
   Bode plots, LQR and Kalman filters in a few lines of Python.

3. **[Underactuated Robotics: Russ Tedrake, MIT](http://underactuated.csail.mit.edu/)**  
   Where control meets real robot dynamics.

4. **[Drake](https://drake.mit.edu/)**  
   From equations to a simulated robot.

His advice after that: learn PID properly, then LQR. In his words, those two will take you further on real hardware than the other 50 links on the full list combined.

---

## His Control Systems series

The post also promotes a Substack series that covers the same ground:

- [Control Systems, Part 1: PID](https://akshetpatel.substack.com/p/control-systems-for-robotics-engineers)
- [Control Systems, Part 2: LQR](https://akshetpatel.substack.com/p/control-systems-part-2-lqr)

---

## A tip from the comments

One commenter suggests adding a step beside the lectures: build a simple plant model yourself before you tune anything. Comparing PID and sliding-mode control on a monowheel in Simulink, they found that most of what they learned came from the model rather than the gains.

---

## Related on this site

For a longer course-by-course route through the same material, see [7 Free Control Theory Courses for Robotics]({{ site.baseurl }}/library/courses/robotics/2026/09/28/seven-free-control-theory-courses/), which also draws on Akshet Patel's recommendations.

---

*Source: [Akshet Patel on LinkedIn, "Control Theory Learning Path: PID, LQR, MPC"](https://www.linkedin.com/posts/akshetpatel_most-control-lists-teach-you-every-controller-share-7535409444084666368-nFQP/) · Profile: [linkedin.com/in/akshetpatel](https://uk.linkedin.com/in/akshetpatel)*
