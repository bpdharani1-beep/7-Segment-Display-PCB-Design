# 7-Segment Display PCB Design

## Project Overview

This project presents the design and development of a 7-Segment Display PCB using Cadence Allegro. The design is intended to display numeric values using LED segments controlled through proper circuit design and PCB layout practices.

## Design Concept

A 7-segment display consists of 7 LED segments (A–G) and an optional decimal point (DP). Each segment is controlled individually to represent numeric values from 0 to 9.

## Design Flow

### 1. Schematic Design

* Designed circuit for 7-segment display using LED segments.
* Defined individual segment connections (A, B, C, D, E, F, G, DP).
* Added current limiting resistors for each segment.

### 2. Segment Mapping

* Mapped input signals to corresponding LED segments.
* Ensured correct logic for numerical display representation.

### 3. PCB Layout Design

* Placed 7-segment display footprint on PCB.
* Arranged supporting components such as resistors.
* Maintained proper spacing and alignment.

### 4. PCB Routing

* Routed segment lines from controller/interface to display pins.
* Ensured clean routing without short or open connections.

### 5. Design Rule Check (DRC)

* Performed DRC to verify PCB electrical and layout correctness.
* Fixed design violations before final output.

### 6. Manufacturing Outputs

* Generated Gerber files for fabrication.
* Generated NC Drill files for drilling information.

### 7. Final Verification

* Verified Gerber and NC Drill files using ViewMate.
* Checked alignment, segment connectivity, and PCB integrity.

## Tools Used

* Cadence Allegro PCB Designer
* ViewMate

## Skills Demonstrated

* Schematic Design
* PCB Layout Design
* Segment Mapping
* Component Placement
* PCB Routing
* Design Rule Check (DRC)
* Gerber Generation
* NC Drill File Generation
* PCB Verification

## Project Outputs

* 7-Segment Display Schematic
* PCB Layout Design
* Gerber Files
* NC Drill Files
* ViewMate Verification

## Author

ECE Student | PCB Design Enthusiast
