# Archytas: Automated Visual Trash Sorting

## Project Overview

Archytas is a small-scale prototype exploring how computer vision and robotics could help sort objects. In our demonstration, Boston Dynamics Spot brings a collection bin to a tabletop area. An overhead camera identifies test objects and reports their shape and position for a robotic arm sorting workflow.

This is a prototype using test objects; it is not a finished system for sorting real-world waste.

## How It Works

1. Spot brings the collection bin to the tabletop pickup area.
2. An OpenMV Cam H7 Plus camera captures an image of the test objects.
3. The camera model detects the test-object classes: **Cube** and **Cylinder**.
4. The camera sends the detected shape and pixel position through USB serial communication at 115200 baud.
5. The robot-control workflow uses the detection information for the sorting process.

The camera sends data in JSON format, for example:

```json
[{"shape":"square","size":21,"position":{"x":168,"y":110}}]

## Tool Reference
- Dexter Development Environment (DDE): https://github.com/cfry/dde
