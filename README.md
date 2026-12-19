# GoldenHour Node: Team YUTA

Low-cost two-wheeler crash alert that sends a dispatch-ready,
confidence-tagged message to a control room.

## Problem
Road deaths in India rose from 94,968 (2005) to 1,77,175 (2024)
while accidents rose only about 11% (MoRTH). A lone rider often has
no automatic path into the emergency system.

## How it works
1. Detect: IMU on an STM32 flags an impact and checks the bike's
   end state (tilted and stopped vs upright and moving).
2. Verify: 20-30 second buzzer and cancel button.
3. Alert: location, time, severity and confidence sent via cellular
   modem to a control-room receiver.
4. Log: signal strength recorded along the ride.

## Contents
- firmware/   STM32 code [describe what is actually included]
- receiver/   mock control-room script that logs each alert as a ticket
- data/       bench test logs [if any]
- docs/       idea submission and pitch deck

## Hardware
STM32 board, IMU, GPS, cellular modem, buzzer, button.

## Current stage
[Idea with a defined test plan / Bench prototype: edit to match
reality.] Nothing here has been tested on real crashes.

## How to run
[Steps to flash the firmware and start the receiver.]

## Limits
Riders only (not pedestrians). A stopped bike does not prove an
injured rider. 112/1033 integration is a pilot dependency; the
prototype sends to a mock receiver.

## Team
Palaniraj M (leader), Nithish Kumar M, Priyadharshan S,
Shamvas Raja M
