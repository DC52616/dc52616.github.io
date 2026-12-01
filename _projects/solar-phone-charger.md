---
layout: project
title: "Solar-Powered USB Charger"
description: "A solar panel, a lithium-polymer battery, and a boost converter combined into a compact USB charger, with measurements of the converter's efficiency at three loads and an analysis of how much power the panel could really deliver. ENGR 40M Project 1."
date: 2025-10-01
categories: [Electronics, Solar, Power, Measurement]
featured_image: "/assets/images/projects/solar-phone-charger/featured.jpg"
gallery:
  - file: "/assets/images/projects/solar-phone-charger/featured.jpg"
    description: "The finished charger connected to a phone, which shows that it is charging"
  - file: "/assets/images/projects/solar-phone-charger/panel-top.jpg"
    description: "Top view: solar panel, battery, series diode, and converter board"
  - file: "/assets/images/projects/solar-phone-charger/demo-top.jpg"
    description: "The charger with the battery under a clear plastic cover"
  - file: "/assets/images/projects/solar-phone-charger/battery-cover.jpg"
    description: "The lithium-polymer cell held on the panel with foam pads and a clear plastic cover"
  - file: "/assets/images/projects/solar-phone-charger/module-edge.jpg"
    description: "The converter board with its USB output, and the series diode mounted on the panel"
  - file: "/assets/images/projects/solar-phone-charger/in-hand.jpg"
    description: "The finished charger"
---

## Overview

The first project in ENGR 40M was a solar-powered USB charger. A small solar panel charges a lithium-polymer battery, and a boost converter turns the battery's 3.7 V into the 5 V that a USB device expects. I first characterized the converter on the bench, then built the charger and tested it by charging a phone.

## How it's wired

- **Panel to battery:** the solar panel charges the battery directly, through a **diode** in series. The diode stops current from flowing back into the panel when it is dark.
- **Battery to USB:** the battery feeds a small **DC-DC converter board** that steps 3.7 V up to 5 V and provides a USB-A output.
- **Parts:** a 2,400 mAh lithium-polymer cell (the label on mine reads about 2,500 mAh), the converter board, the panel, the diode, and a clear plastic sheet and double-sided tape for the package.
- **Build:** I soldered the connections following the circuit I drew beforehand, using black wire for ground and red for the supply, which is the standard convention. The components are stuck to the back of the panel with double-sided tape, with the exposed contacts insulated and the battery covered by a clear plastic sheet.

## Characterizing the converter

Before building anything, I measured how much power the converter wastes.

- **Idle:** with nothing plugged into the USB port, the converter draws about **0.7 mA** from the battery.
- **Loaded:** I put three load resistors on the USB output, measured the battery's input power (voltage times current) and the resistor's output power, and divided the two to get the efficiency. I kept the ammeter in the circuit for all readings, so every measurement was made under the same conditions, and I measured each resistor's actual value first because of the 5% tolerance.

| Load | Battery voltage | Battery current | Input power | Output voltage | Output power | Efficiency |
|---|---|---|---|---|---|---|
| 82 Ω (81.5 Ω) | 3.80 V | 115.7 mA | 0.44 W | 5.08 V | 0.32 W | 73% |
| 27 Ω (26.9 Ω) | 3.71 V | 0.27 A | 1.00 W | 5.02 V | 0.94 W | 94% |
| 13.5 Ω (13.8 Ω) | 3.54 V | 0.56 A | 1.98 W | 4.89 V | 1.73 W | 87% |

The best efficiency was **94% at the 27 Ω load**, about two points above the 92% quoted for the board. That is within what I'd expect from meter and resistor tolerances, so I would treat it as "about the advertised value" rather than better than it. Efficiency was lowest at the lightest load, where the converter's fixed losses are a larger share of a small output.

## How much current does the phone draw?

I could not put an ammeter in the phone's USB line, so I worked it out from the battery side. With the phone connected, the battery supplied **1.68 A at 3.48 V**, which is about 5.85 W. Using the average of my three efficiency measurements, 85%, the converter delivered about 4.95 W at 5 V, so the phone was drawing roughly **1 A**.

## Analysis: how much of the panel's power are we using?

The panel is rated for 1 W in direct sunlight, but it only produces that at about 7 V, where its current is around 150 mA. Because the battery is connected straight to the panel, it forces the panel to run at 3.7 V instead. At 3.7 V the panel delivers about 150 mA, so the battery receives roughly **0.55 W**, a little over half the rating. To collect more, the panel should operate near 7 V, either with a higher-voltage battery or, more practically, with a converter between the panel and the battery that lets the panel sit at its best operating point while the battery stays at its own voltage.

## What I learned

- Efficiency is not constant: it depends on the load, so a single datasheet number hides a lot.
- You can estimate a quantity you cannot measure directly, like the phone's current, from quantities you can, if you also know the efficiency.
- Connecting a source directly to a battery wastes some of the source's capacity, because the battery sets the operating voltage.
