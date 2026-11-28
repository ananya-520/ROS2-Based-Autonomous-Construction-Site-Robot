# ROS2-Based-Autonomous-Construction-Site-Robot

A ROS 2 system for the TurtleBot3 that maps a construction site, then uses Nav2 to autonomously navigate to a user-selected zone (Material Storage, Mechanical, or Electrical) while avoiding obstacles. During navigation, an OpenCV vision node stops the robot on a red A4 sheet and resumes the same goal on a green one. On arrival, the robot verifies it reached the correct zone by detecting coloured markers, counting shapes with OpenCV, and identifying objects with a CNN, then reports whether the detected zone matches the requested one.

Features
- SLAM mapping and map-based navigation with Nav2 (no hard-coded paths)
- Python destination selector for choosing a construction zone
- Red/green sheet detection integrated with navigation control
- Colour- and shape-based zone recognition and marker counting (OpenCV)
- CNN-based object identification within a zone
- Destination verification with a match/mismatch result
- Multi-node architecture started from a single launch file

Tech stack: ROS 2, Nav2, SLAM, TurtleBot3, Python, OpenCV, CNN

This project is designed and developed in collaboration with **Muneeba Ismail** and **Rana Nagi** created as a part of _ECTE477 - Programming Autonomous Systems_ Project Requirements under Computer and Autonomous Systems Engineering course in UOWD.
