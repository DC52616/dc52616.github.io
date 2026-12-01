---
layout: project
title: "8x8 LED Array and Music Visualizer"
description: "A hand-soldered 8x8 LED array driven by time-division multiplexing on an Arduino, then turned into a music-reactive level display with an audio input, a biasing circuit, and an amplified speaker. ENGR 40M."
date: 2025-11-15
featured: false
categories: [Electronics, Arduino, Audio, Soldering]
featured_image: "/assets/images/projects/led-music-visualizer/featured.jpg"
gallery:
  - file: "/assets/images/projects/led-music-visualizer/featured.jpg"
    description: "Finished board: Arduino, 8x8 LED array, audio input and amplifier, and speaker"
  - file: "/assets/videos/led-music-visualizer/music-1.mp4"
    description: "The array reacting to music (clip 1)"
  - file: "/assets/videos/led-music-visualizer/music-2.mp4"
    description: "The array reacting to music (clip 2)"
  - file: "/assets/videos/led-music-visualizer/music-3.mp4"
    description: "The array reacting to music (clip 3)"
  - file: "/assets/videos/led-music-visualizer/music-4.mp4"
    description: "The array reacting to music (clip 4)"
  - file: "/assets/videos/led-music-visualizer/led-test.mp4"
    description: "Testing the array by lighting each LED one at a time"
  - file: "/assets/images/projects/led-music-visualizer/led-array.jpg"
    description: "The soldered 64-LED array with transistors and resistors, before the Arduino was fitted"
  - file: "/assets/images/projects/led-music-visualizer/audio-circuit.jpg"
    description: "Audio jack and biasing circuit (resistors and a capacitor) wired onto the board with jumpers"
  - file: "/assets/images/projects/led-music-visualizer/back.jpg"
    description: "Back of the board, with the LEDs mounted on the other side"
---

## Overview

This project had two parts. First I built an 8x8 LED array on a printed circuit board and wrote the code to display any pattern on it. Then I connected an audio signal to the Arduino and made the array react to music.

## Part 1: the LED array

An 8x8 array needs 16 control lines rather than 64. The LEDs are wired in a grid, with each row sharing an anode line and each column sharing a cathode line, and a transistor on each row line to handle the current. Eight resistors limit the current through the columns.

You can only light one row at a time with this wiring, so the display works by **time-division multiplexing**: the code lights row 0 with the right columns on, turns it off, lights row 1, and so on through all eight rows, over and over, fast enough that your eye sees the whole pattern at once. Each row is lit for about a millisecond, so a full refresh takes about 8 ms.

I wrote this in two layers:

- `display(pattern)` takes an 8x8 array of ones and zeros and runs one full multiplexing cycle, so the rest of the code never needs to know about anodes, cathodes, or pin numbers.
- The rest of the program just fills in the pattern array.

To test it, I first flashed each LED on its own to catch any LED soldered backward or any bad joint, then toggled individual LEDs by typing coordinates into the Serial Monitor.

## Part 2: reacting to music

The Arduino's analog input can only read 0 to 5 V, but an audio signal swings above and below zero. So I added a **biasing circuit**: two equal resistors form a voltage divider that holds the input at about 2.5 V, and a capacitor lets the audio signal ride on top of that. The result is the same audio signal centered in the middle of the Arduino's input range.

I checked the Arduino's analog-to-digital converter first by feeding it known voltages and reading back the counts:

| Voltage set | Reading |
|---|---|
| 0 V | 0 |
| 0.99 V | 203 |
| 2.00 V | 409 |
| 2.50 V | 513 |
| 3.01 V | 615 |
| 4.01 V | 821 |
| 5.01 V | 1023 |

That works out to about 205 counts per volt, as expected for a 10-bit converter over 5 V. My music signal swung about 1 V, which after biasing lands at roughly 400 to 600 on the converter, centered on 512.

In code, I subtract 512 to recenter the sample around zero, then map the size of that sample to how many rows of the array to light, from the bottom up, like a level meter. I calibrated the mapping to the actual range of my signal rather than the full range of the converter, so the display uses its full height on real music.

```cpp
int getSample() {
  int raw = analogRead(AUDIO_INPUT_PIN);  // 0-1023, centered near 512
  return raw - 512;                       // now centered around zero
}

void setLEDs(byte pattern[8][8], int sample) {
  int rowsOn = constrain(map(sample, 0, 100, 0, 8), 0, 8);
  // clear the pattern, then light that many rows from the bottom up
}
```

For sound, I added an audio jack and a small amplifier board driving a speaker on the same PCB, so the board takes music in and plays it while it dances.

## Extension: variable brightness

As an analysis question, I worked out how to give each LED 16 brightness levels without changing any hardware. Since the current through each LED is fixed, the lever left is **how long each LED is on per cycle**. The idea is to split each row's time into 16 slices and, in slice *n*, switch on only the LEDs whose brightness value is greater than *n*. An LED with brightness 15 is on for nearly every slice and one with brightness 1 for almost none, so the eye averages them to different levels. Setting a different delay per column does not work, because every LED in a row shares the same on-time window.

## What I learned

- Multiplexing makes 64 LEDs controllable from 16 pins, at the price of each LED being on for only a fraction of the time.
- Testing the circuit's pieces one at a time (LEDs, then the converter, then the biasing, then the music) made it practical to find faults.
- A signal's real range matters: calibrating the display to what my audio actually produced was the difference between a bar that barely moved and one that used the whole array.
