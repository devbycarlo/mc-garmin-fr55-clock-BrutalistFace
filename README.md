# BrutalistFace — Garmin Connect IQ Watch Face

<img src="scrnsht/Screenshot%202026-12-13%20121037.png" width="311" alt="BrutalistFace Preview">

A clean, dark high-contrast watch face tailored for Garmin memory-in-pixel (MIP) displays.

## What it shows
- **Time (HH:MM):** Centered, high-contrast display.
- **Date String:** Day of Week, Day, and Month.
- **Battery Status:** 10 vertical bars (one per 10%), filled to match the current battery level.
- **Ambient Sleep Mode:** Screen black-out when entering low-power mode (wrist down), maximizing battery endurance.

## Setup

### Requirements
- [Garmin Connect IQ SDK](https://developer.garmin.com/connect-iq/sdk/) v4.0+ (System 4)
- VS Code + [Monkey C extension](https://marketplace.visualstudio.com/items?itemName=garmin.monkey-c)

### Build & Run
```bash
# Simulate on Forerunner 55
connectiq
monkeyc -f monkey-brutalist.jungle -o bin/BrutalistFace.prg -d fr55 -y developer_key.der
monkeydoapp -d fr55 -f bin/BrutalistFace.prg
```
