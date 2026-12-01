---
layout: project
title: "Electromagnetic Linear Actuator for Tendon-Driven Robot Hands"
description: "A rack of coils that pulls and pushes a magnet rod to drive a robot-hand tendon with PWM force control, PID position control, and a path toward inductance self-sensing. Undergraduate research in Stanford's Assistive Robotics and Manipulation Lab."
date: 2026-08-21
featured: true
categories: [Research, Robotics, Electromagnetics, Actuators]
featured_image: "/assets/images/projects/em-linear-actuator/featured.jpg"
gallery:
  - file: "/assets/images/projects/em-linear-actuator/poster-approach.jpg"
    description: "Concept: governing equations, the coil design, and the initial test setup (SURI 2026 poster)"
  - file: "/assets/images/projects/em-linear-actuator/early-coil-formers.jpg"
    description: "Early 3D-printed coil formers used to test double-coil spacing (late May)"
  - file: "/assets/images/projects/em-linear-actuator/winding-setup.jpg"
    description: "Printed winding setup for winding multiple coils at once"
  - file: "/assets/images/projects/em-linear-actuator/test-stand.jpg"
    description: "Printed rack-and-pinion test stand to control coil position during force testing"
  - file: "/assets/images/projects/em-linear-actuator/ros2-force-pipeline.jpg"
    description: "ROS2 pipeline with a scale for logging force measurements"
  - file: "/assets/images/projects/em-linear-actuator/poster-manufacturing.jpg"
    description: "Single-coil force/position curve, and the progression from the motorized coil winder to the first and current two-phase racks (poster Figures 2 and 3)"
  - file: "/assets/images/projects/em-linear-actuator/motorized-winder.jpg"
    description: "Motorized winder that winds six coils at a time (July)"
  - file: "/assets/images/projects/em-linear-actuator/first-rack.jpg"
    description: "First full test rack: two phases of 4,000-turn coils (mid-July)"
  - file: "/assets/images/projects/em-linear-actuator/magnet-line.jpg"
    description: "Magnet line with 3D-printed spacers holding the magnets in place along the tendon"
  - file: "/assets/images/projects/em-linear-actuator/poster-positioning.jpg"
    description: "Simulating coil and magnet positioning, and the two-phase layout with inversions every ~15 mm (poster Figure 4)"
  - file: "/assets/images/projects/em-linear-actuator/encoder-pulley.jpg"
    description: "Encoder mounted to the pulley for position sensing, with the scale reading force"
  - file: "/assets/images/projects/em-linear-actuator/test-finger.jpg"
    description: "Proof-of-concept test finger mounted with low-stiffness springs for antagonistic pull"
  - file: "/assets/images/projects/em-linear-actuator/poster-challenges.jpg"
    description: "Inductance versus position (only ~5 mm usable per sense coil) and the force dead zones at the inversion points (poster Figure 5)"
  - file: "/assets/images/projects/em-linear-actuator/thin-coil.jpg"
    description: "Redesigned thin-wall coil: peak force went from 21 g to 46 g with one magnet"
  - file: "/assets/images/projects/em-linear-actuator/thin-coil-racks.jpg"
    description: "Printed rack for the thin coils"
  - file: "/assets/images/projects/em-linear-actuator/heat-test.jpg"
    description: "Smaller coils get very hot in about 15 minutes, and the PLA rack warps"
  - file: "/assets/images/projects/em-linear-actuator/featured.jpg"
    description: "Full finger setup: ORCA finger, 2 DoF, driven by two racks"
  - file: "/assets/images/projects/em-linear-actuator/poster-results.jpg"
    description: "Current design specs, sine-wave force tracking at 0 g and 54 g, and the 2-DoF actuation setup (poster Figure 6)"
  - file: "/assets/images/projects/em-linear-actuator/poster-nextsteps.jpg"
    description: "Simulated force versus position for two phases (~350 g minimum) and three phases (~500 g minimum), and the next steps (poster Figure 7)"
  - file: "/assets/images/projects/em-linear-actuator/poster-full.jpg"
    description: "SURI 2026 poster"
---

## Why this project exists

Most robot hands are either direct-drive (motors at every joint, which makes a human-sized form factor hard) or tendon-driven (motors and spools, which are expensive, hard to backdrive, need retensioning, and give poor tendon force and position feedback). Soft "muscle" alternatives like HASEL and LCE actuators are compact but slow, low-force, or have demanding voltage and thermal requirements.

This project explores an **electromagnetic (EM) linear actuator** as a third option: a compact module that could combine the compactness of soft actuators with the speed and force control of motors, with inductance-based self-sensing and natural backdrivability. The long-term goal is a cheaper, simpler "muscle" module that can drop into any tendon-driven hand, for example ORCA-style fingers.

Work done with Jacob Lynn, advised by Ankush Dhawan and Shalika Neelaveni, under Prof. Monroe Kennedy III. Presented at the Stanford SURI poster session (summer 2026) and continuing this fall.

## How it works

- A **rack of coils** surrounds a rod of permanent magnets attached to the tendon. Current through a coil makes a field that pulls or pushes on the nearby magnets.
- **Every other coil is inverted** so the rack generates pull and push at the same time, roughly doubling the force on the magnet line.
- Small **sense coils** sit alongside the drive coils so that position can, in principle, be read from inductance change.
- Force on a magnet comes from the gradient of the coil's field acting on the magnet's magnetization, and the field of each coil scales with turns, current, and geometry. I used these relationships to simulate stacked coils and pick coil spacing.

## Design

The current design uses a **two-phase rack**. The two phases are offset so that when one phase is at an inversion point (where its force passes through zero), the other is at high force.

- Inversion of the current every ~15 mm
- Coils spaced 13.5 mm center to center, with magnet pairs spaced 27 mm center to center
- Thin coils, about 2,500 turns each, 11.43 mm ID by 20 mm OD by 10.6 mm thick
- Rack and magnet line weigh about 36 g per phase
- Simulations projected a minimum force of ~350 g for two phases and ~500 g for a three-phase system

## What I built

- **Hardware and manufacturing:** CAD for the coil formers and rack, a motorized coil-winding setup, and the assembled two-phase rack with magnet line, encoder, and pulleys.
- **Test apparatus:** a scale-based force measurement setup connected to a ROS pipeline, used to characterize force versus position for single coils and full racks.
- **Control:** force control by applying a PWM duty cycle to each coil as a fraction of the maximum available force at that position, and position control with PID plus feedforward when there is a load on the tendon, using an encoder for position.
- **Integration:** a 2-DoF finger setup (PIP and MCP joints) driven by the actuator.

## Results so far

- Force control works: sine-wave and on/off force profiles tracked on the scale.
- Position control works: the actuator holds position with PID, and antagonistic motion was demonstrated.
- A stronger rack with full-length magnets and the thin coils pulls **400-460 g**.
- Thinning the 4,000-turn coil (outer diameter 15.9 mm down to 11.43 mm, wall 2.5 mm down to 0.635 mm) raised single-coil strength from 21 g to 46 g with one magnet.
- The thin coils (20 mm outer diameter) are about as strong as the larger ones, so the whole rack fits in roughly an 80 mm x 80 mm box, the same size as the ORCA hand.
- Position control with PID plus feedforward works with a 50 g load, and force control based on position looked accurate to about +/- 2 g in early testing.
- A full finger setup with an ORCA finger, 2 DoF, and two racks printed as a single body, with new tensioning setups for the extra strings.

## Force control demo

The actuator tracking a commanded force profile, using a per-coil PWM duty cycle based on the magnet's position.

<div style="position:relative; padding-bottom:56.25%; height:0; margin:1.5rem 0;">
  <iframe src="https://drive.google.com/file/d/1XgJkvWTqGlXQGUpLgoSvFbz_argNIwxq/preview"
          title="Force control demo"
          style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;"
          allow="autoplay" allowfullscreen></iframe>
</div>

## Challenges

- **Dead zones at inversion points.** If the real inversion point is off from the theoretical one by about a millimeter, the two phases partially cancel and the force dips. Small position-measurement errors (~0.5 mm) make this worse.
- **Inductance sensing.** Only a small (~5 mm) region around each sense coil gives a usable position estimate, so I have had to tune to specific ranges, and encoder feedback is used for now.
- **Heat.** The smaller coils get very hot in about 15 minutes, and the PLA racks warp. The plan is to machine the racks out of aluminum so they double as heat sinks, and to run a heat stress test to see whether the actuator can run for the length of the poster session.
- **Many redesigns** of the test setup before the data became usable.

## Next steps

- Revisit inductance sensing and make it work for position feedback
- Test other coil spacings and a three-phase rack
- Integrate a stronger rack with an ORCA finger for a 2-3 DoF finger, and teleoperate it via Python/ROS
- Fine-tune position control and verify it with a camera and AprilTag
- Work out the number and spacing of inductance sense coils per rack (about 9 per rack)
- Machine the rack from aluminum as a heat sink for the coils
- Continue into the fall toward a paper submission and a scaled-up multi-finger hand

## Things I tried along the way

- **Steel core:** it strongly attracted the magnets, but the force barely changed between the coils being on and off, so a ferromagnetic core did not help.
- **Extra inductance turns and a metal wrap on the magnet:** neither extended the usable sensing range.
- **Three phases and double magnets (in simulation):** a third phase gave much more force and a much flatter force/position curve, and interleaving a second set of flipped magnets roughly doubled the force, at the likely cost of inductance sensing.
- **Winding:** moved from a hand-wound setup to a motorized winder with no drill that winds six coils at a time.
