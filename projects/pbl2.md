<p align="right"><strong>English</strong> | <a href="pbl2.ja.md">日本語</a></p>

# PBL 2 · Vision-based assistive walker

[Back to profile](../README.md) · [All projects](INDEX.md)

**Computer vision · Hardware integration · Audio guidance · Ritsumeikan University**

Our PBL2 team built a walker-mounted prototype that detects indoor obstacles, estimates their distance, and provides directional audio guidance. The project brought computer vision into a physical assistive device, with a poster and hands-on demonstration of the system.

<a href="../assets/pbl2-team-demo.jpg"><img src="../assets/pbl2-team-demo.jpg" alt="PBL2 project demonstration with the assistive-walker prototype and poster" width="360"></a>

## The problem

A traditional walker provides physical support, but does not tell its user what is nearby. We explored how a camera and audio feedback could help older adults notice obstacles such as chairs, tables, and people while moving indoors.

## What we built

- **Obstacle detection:** a YOLO11n model to identify indoor objects.
- **Distance information:** RGB-D sensing with an Intel RealSense depth camera.
- **Directional audio:** spoken guidance to communicate the location of obstacles.
- **Physical integration:** a walker-mounted system with a mini PC, speaker, and supporting electronics.

The poster reports real-time operation, with stronger detection of large, static objects and challenges around people, movement, and occlusion. These observations point toward improving detection stability and making audio prompts clearer and less repetitive.

## Poster and demonstration

**Computer Vision-Based Obstacle Detection with Audio Navigation Guidance for Assistive Walkers**

**Poster authors:** Mahiro Ueda · Jake Smith · Bien Cuenca  
**Lab:** Visual Information Engineering Laboratory

<a href="../assets/pbl2-poster-demo.jpg"><img src="../assets/pbl2-poster-demo.jpg" alt="Presenting the PBL2 research poster beside the walker-mounted prototype" width="320"></a>

[Open the poster photograph at full size](../assets/pbl2-poster-demo.jpg)

## Connection to my research

PBL2 provides the hands-on background to my interest in camera-based assistive mobility. The later [Shaky Walker research](visionpath.md) focuses on how gait-induced camera motion affects real-time object detection and is selected for presentation at AROB in January 2027.
