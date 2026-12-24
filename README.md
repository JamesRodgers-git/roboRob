# roboRob

**A distributed robotics platform combining onboard AI perception with real-time motion control across two Raspberry Pi systems.**

## Overview

roboRob is a working robotics prototype that demonstrates hardware and software integration in a real-world, safety-critical environment. It separates high-level perception from low-level motor control:

- **RoboBrain:** A Raspberry Pi 5 and Hailo-10H AI accelerator run dual-camera perception, semantic segmentation, stereo depth processing, and traversability analysis.
- **RoboWheels:** A Raspberry Pi Zero 2 W receives AI commands and radio control, then manages motor actuation, braking, fail-safes, and speed and acceleration limits.

The systems communicate through an auto-reconnecting USB serial connection using newline-delimited JSON. The project also includes stereo camera calibration, Hailo inference support, radio-control override, automated deployment, and comprehensive component tests.

**Technologies:** Python, Raspberry Pi, Hailo AI, OpenCV, Picamera2, USB serial, CRSF radio, GPIO motor control

## RoboWheels in action

<table>
  <tr>
    <td width="50%">
      <img src="assets/PXL_20260515_193718843.jpg" alt="RoboWheels electronics and wiring on the chassis" />
    </td>
    <td width="50%">
      <img src="assets/img-20260515-145347-d0-P0-0.jpg" alt="RoboWheels driving outside under remote control" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Electronics bay</strong></td>
    <td align="center"><strong>Outdoor drive test</strong></td>
  </tr>
</table>

[Watch the remote-control drive demo on Vimeo](https://vimeo.com/1192709597)

## Project layout

| Directory | Hardware | Role |
|-----------|----------|------|
| [robowheels/](robowheels/) | Raspberry Pi Zero 2 W | Motion: CRSF radio, motors, brakes, USB gadget AI serial |
| [robobrain/](robobrain/) | Raspberry Pi 5 + AI HAT+ | Perception and AI movement commands to robowheels |
