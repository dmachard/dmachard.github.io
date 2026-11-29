---
title: "My first PCB in decades: an open-source solar PMU for low-power IoT (BQ25185 + 18650 + INA226)"
summary: "An open-source solar power management unit for 3.3 V IoT devices, with eight weeks of outdoor battery data."
date: 2026-11-29T00:00:00+01:00
draft: false
tags: ['pcb', 'solar', 'iot', 'esp32']
pin: false
---

# My first PCB in decades: an open-source solar PMU for low-power IoT (BQ25185 + 18650 + INA226), 8 weeks of real-world data

I hadn't designed a circuit in decades. This is my first board since coming back to it: a solar power management unit for ultra-low-power IoT nodes (any 3.3 V device: ESP32, ...).

[![My first PCB in decades: an open-source solar PMU for low-power IoT](https://github.com/dmachard/solar-pmu/raw/main/hardware/board_3d.png)

It has now been running outdoors for 8 weeks without interruption.

Test setup: One solar panel (cnc110x69-5 5V 250mA) powering an ESP32 C3 LoRa node that sends a reading every 1 min. Battery voltage is logged with Prometheus.

Everything is open (schematic, PCB, BOM): [github.com/dmachard/solar-pmu](https://github.com/dmachard/solar-pmu).
