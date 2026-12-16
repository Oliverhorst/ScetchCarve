# CNC Drawing App (CNC-Zeichen-App)

**Draw, generate G-code and mill, right on your tablet.**

A free app for GRBL machines: draw shapes with your finger, choose how to mill them and send the job to your machine via USB.

![Drawing screen](screenshots/drawing.png)

## Features

- **Draw:** line, angle, freehand, radius, polygon, rectangle, circle, text and gear
- **Edit:** enter dimensions, rotate, copy, undo, check contours for gaps
- **Mill:** outside, inside or on the line; cut through, engrave, pocket, V-carve, holding tabs
- **Preview:** toolpaths, 3D view and simulation of the milled board
- **Relief:** mill grayscale images as 3D reliefs
- **Languages:** English and German

## Machine control

![Machine](screenshots/machine.png)

Show position, jog axes, set zero, start, pause and stop jobs.

## Requirements

- Android tablet with USB OTG (built for the Redmi Pad Pro 2)
- CNC router running GRBL
- USB cable or OTG adapter

## Installation

1. Download the latest APK from [Releases](../../releases)
2. Open the file and allow installation from unknown sources
3. Connect the machine and tap **Machine → Connect** in the app (usually 115200 baud)

## Quick start

1. Set origin, work area and board thickness under **Options**
2. Draw a shape
3. Select it and set up **Mill**
4. Check the **Preview**
5. Generate **G-Code** and tap **To machine**

The full manual is available in the app under **Help**.

## Safety

> Clamp the workpiece firmly, check the zero point, keep the emergency stop within reach and never leave the machine unattended. Do a dry run in the air before first use. Use at your own risk.
