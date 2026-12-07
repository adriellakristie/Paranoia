# PARANOIA

An interactive horror-inspired animation exploring Indonesian cultural characters through an unsettling visual transformation.

## Overview

**PARANOIA** is a creative coding project built with [p5.js](https://p5js.org/), featuring two traditional Indonesian *Ondel-Ondel* characters. What begins as a playful, colorful scene gradually transforms into a psychological horror sequence.

Through animated eye movements, flickering lights, sudden color changes and distorted character appearances, the project explores how familiar cultural figures can take on an entirely different atmosphere through visual storytelling.

The animation unfolds automatically through a series of timed scenes, building suspense before eventually returning to its original state.

## Storyline

The animation consists of 10 scenes, progressing from normalcy to paranoia and back again.

| Scene | Description |
|---|---|
| 00 | **Normal** – Two Ondel-Ondel characters appear in their original colors. |
| 01 | **Something's Off** – The characters shift their eyes toward each other while mysterious eyes begin appearing in the background, following the viewer's mouse. |
| 02 | **Flicker** – The screen begins flickering as the characters start shaking. |
| 03 | **Blackout** – The screen cuts to black. |
| 04 | **Red Eyes** – Glowing red eyes emerge from the darkness. |
| 05 | **The Stare** – The red eyes face forward, staring directly at the viewer. |
| 06 | **Color Distortion** – The background and characters rapidly cycle through randomized RGB colors. |
| 07 | **The Transformation** – The Ondel-Ondel return in a darker, more sinister red color palette. |
| 08 | **Final Flicker** – The screen flickers again, accompanied by increasingly erratic movement. |
| 09 | **Back to Normal** – The original characters and colors return, bringing the sequence to an end. |

## Features

- **Interactive Background Eyes:** Hidden eyes appear in the background and become more visible as the mouse moves closer to them.
- **Animated Eye Movement:** The characters' pupils shift to create the illusion of interaction and awareness.
- **Progressive Flickering:** Lighting effects gradually increase in speed to build tension.
- **Character Shaking:** Randomized horizontal and vertical displacement creates unsettling movement.
- **RGB Color Randomization:** Characters and backgrounds cycle through randomly generated colors.
- **Visual Transformation:** Original character colors are replaced with a darker red palette during the horror sequence.
- **Timed Scene Transitions:** Each scene progresses automatically according to its assigned duration.

## Technical Implementation

**Built with:** JavaScript, p5.js

The project uses object-oriented programming to manage the two Ondel-Ondel characters and a time-based scene management system to coordinate the animation.

Key implementation concepts include:

- **Object-Oriented Programming:** Character instances are created using a custom `Ondelondel` class, with customizable attributes such as skin, body, lip, crown and gem colors.
- **Scene Management:** A state-based system controls the progression of the animation using a scene counter and elapsed time.
- **Animation Timing:** `millis()` tracks elapsed time, allowing each scene to transition automatically based on predefined durations.
- **Randomization:** `random()` generates unpredictable color changes, character movements and visual effects.
- **Mouse Interaction:** Mouse coordinates are used to calculate the visibility of background eyes based on distance.
- **Dynamic Rendering:** `push()` and `pop()` isolate drawing transformations and visual states.

## How to Run

1. Clone or download this repository.
2. Open the project in a local development environment.
3. Make sure the p5.js library is included.
4. Run the project using a local server or the p5.js Web Editor.

The animation begins automatically when the sketch loads.

## Project Notes

This project was created as an exploration of creative coding, animation and visual storytelling, using a familiar element of Indonesian culture as the foundation for an unexpected horror experience.
