---
layout: project
title: "Smart Useless Box"
description: "A motorized useless box that flips its own switch off and retreats, rebuilt as a finite state machine on an Arduino with a limit switch, an H-bridge motor driver, and two behavior tricks. ENGR 40M."
date: 2025-10-15
categories: [Electronics, Arduino, Embedded, Finite State Machine]
featured_image: "/assets/images/projects/smart-useless-box/featured.jpg"
gallery:
  - file: "/assets/images/projects/smart-useless-box/featured.jpg"
    description: "Finished Smart Useless Box in its clear acrylic enclosure"
  - file: "/assets/videos/smart-useless-box/demo-1.mp4"
    description: "The finished box in action (clip 1)"
  - file: "/assets/videos/smart-useless-box/demo-2.mp4"
    description: "The finished box in action (clip 2)"
  - file: "/assets/videos/smart-useless-box/demo-3.mp4"
    description: "The finished box in action (clip 3)"
  - file: "/assets/videos/smart-useless-box/bench-test.mp4"
    description: "Testing the box on the bench"
  - file: "/assets/images/projects/smart-useless-box/electronics.jpg"
    description: "Arduino and motor driver on the breadboard, wired to the gearmotor"
  - file: "/assets/images/projects/smart-useless-box/midbuild.jpg"
    description: "Mid-build: breadboard, gearmotor, battery holder, and the toggle switch on the lid"
  - file: "/assets/images/projects/smart-useless-box/motor-battery.jpg"
    description: "Gearmotor, battery holder, and breadboard laid out inside the acrylic box"
  - file: "/assets/images/projects/smart-useless-box/switch-lid.jpg"
    description: "Toggle switch mounted through the acrylic lid"
  - file: "/assets/images/projects/smart-useless-box/switch-terminals.jpg"
    description: "Wires soldered to the toggle switch terminals"
  - file: "/assets/images/projects/smart-useless-box/limit-switch.jpg"
    description: "Limit switch soldered and mounted inside the box"
  - file: "/assets/videos/smart-useless-box/soldering.mp4"
    description: "Soldering the box wiring"
  - file: "/assets/images/projects/smart-useless-box/lid-open.jpg"
    description: "Inside view with the lid open"
---

## Overview

A useless box is a box with a switch on it. Flip the switch on and a finger comes out of the box to flip it back off, then retreats. For ENGR 40M I took the original analog design, replaced its control circuit with an Arduino, and then made the box behave in new ways in software.

## Hardware

- **Controller:** an Arduino on a breadboard, powered from a small battery pack through its 5V pin.
- **Motor drive:** a small H-bridge motor driver breakout driving a gearmotor. Two input pins set the direction, so one combination goes forward, the other reverses, and both low stops the motor.
- **Inputs:** a toggle switch (the one the finger flips) and a limit switch that tells the box when the finger is fully retracted. Both use the Arduino's internal pull-up resistors.
- **Enclosure:** a clear acrylic box with the motor, finger, and electronics inside.

I built it up one stage at a time: motor driver first (checking forward, reverse, and stop by hand with the inputs tied to power and ground), then the motor, then the Arduino, then the switches. Testing each stage before adding the next made the bugs much easier to find.

## Software: a finite state machine

The control logic is a three-state machine written with a `switch` statement.

- **IDLE:** the motor is stopped. When the toggle switch changes from off to on, move to EXTENDING. Remembering the previous switch state means holding the switch on does not retrigger anything.
- **EXTENDING:** drive the finger out while the toggle is on. Once the finger flips it off, stop, wait a moment, and move to RETRACTING.
- **RETRACTING:** reverse the motor until the limit switch is pressed, stop briefly, and return to IDLE.

All the waits use `millis()` timers rather than `delay()`, so the loop keeps reading the switches the whole time.

```cpp
enum State { IDLE, EXTENDING, RETRACTING };
State currentState = IDLE;

void loop() {
  int toggleState = digitalRead(SWITCH1);  // HIGH = on
  int limitState  = digitalRead(SWITCH2);  // HIGH = finger fully retracted

  switch (currentState) {
    case IDLE:
      stopMotor();
      if (toggleState == HIGH && !wasToggleHigh) currentState = EXTENDING;
      wasToggleHigh = (toggleState == HIGH);
      break;

    case EXTENDING:
      if (toggleState == HIGH) {            // still on: keep reaching
        motorForward();
        pauseStart = 0;
      } else {                              // flipped off: pause, then retract
        stopMotor();
        if (pauseStart == 0) pauseStart = millis();
        else if (millis() - pauseStart >= pauseDelay) {
          currentState = RETRACTING;
          pauseStart = 0;
        }
      }
      break;

    case RETRACTING:
      // ... reverse until the limit switch is pressed, then return to IDLE
      break;
  }
}
```

## The tricks

I made two variants that change the box's personality:

1. **Delayed retraction:** after flipping the switch off, the finger stays out for two seconds (instead of half a second) before it pulls back, as if it is admiring its work.
2. **Hesitation:** when the switch is turned on, the box waits a full second before the finger starts moving, so it seems to think about it first. Once the switch is off, it retracts straight away.

Each trick is a small change to a timer and one state, which is a good argument for the state machine: the behavior lives in one place instead of being scattered through the code.

## What I learned

- Building in stages and testing each one before moving on saves a lot of debugging.
- Tracking the previous switch state is what keeps a held switch from retriggering the box.
- Non-blocking timing with `millis()` keeps the box responsive, where `delay()` would make it miss switch changes.
