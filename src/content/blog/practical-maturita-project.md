---
title: '[IT] HUD using MCU'
description: 'My secondary school graduation project: a head-up display for older cars built around an Arduino, with my own PCBs and 3D-printed cases.'
pubDate: 'April 25 2026'
heroImage: '../../assets/projects/pmp/pcb-board.jpg'
---

For my graduation project at secondary school (2023/2024) I built a head-up display for older cars that don't have one. The idea: a cheap Bluetooth OBD-II adapter plugs into the car, a microcontroller asks it for things like speed or RPM, and the value shows up on a small display that reflects onto a clear plate on the dashboard.

I did the whole thing myself: the Arduino code (Wiring, C/C++), the circuits, the PCBs (designed in ExpressPCB and etched at home) and 3D-printed cases modelled in TinkerCAD. It's split into three boxes: the "brain" with the Arduino and a Bluetooth module, the display with three seven-segment digits, and a small controller with two buttons to switch between values.

It was the first time I had to put programming, electronics and 3D modelling together into one product. It was a pretty stressful process, but I learned a lot and in the end it got a B.

![The display on the dashboard](../../assets/projects/pmp/img189.jpg)
