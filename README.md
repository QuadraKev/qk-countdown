# QK Countdown - iCUE Dashboard Widget

A countdown timer widget for the **Corsair Xeneon Edge**, built for iCUE's LCD widget system. Counts down to a configurable target date and time with a progress bar.

---

## How It Works

Set a target date and optional event name in the widget settings. The widget displays a live countdown showing days, hours, minutes, and seconds until the target. A progress bar fills as time passes. When the countdown reaches zero, it displays "Complete!"

### Features

- Configurable target date and time (year, month, day, hour, minute)
- Optional event name label
- Live countdown with days, hours, minutes, seconds
- Progress bar showing elapsed time
- "Complete!" state when countdown finishes
- Target date displayed below the countdown

---

## Requirements

- Corsair iCUE (built and tested on 5.41.42)
- Corsair Xeneon Edge (or compatible dashboard LCD display)

---

## Setup

1. Download the widget files from the [Releases](https://github.com/QuadraKev/qk-countdown/releases) page.
2. Copy files into your iCUE widgets directory (typically `C:\Program Files\Corsair\Corsair iCUE5 Software\widgets`):
   - `QKCountdown.html` and `QKCountdown_translation.json` into `widgets\`
   - `qk-countdown.svg` into `widgets\images\`
3. Restart iCUE for the new widget to appear in the widget picker.
4. Add the widget to your Xeneon Edge dashboard in iCUE.
5. Configure the target date in the widget settings.

---

## Settings

| Setting | Description |
|---------|-------------|
| **Event Name** | Optional label displayed above the countdown |
| **Year** | Target year (2024-2100) |
| **Month** | Target month (1-12) |
| **Day** | Target day (1-31) |
| **Hour (0-23)** | Target hour in 24-hour format |
| **Minute** | Target minute (0-59) |
| **Text Color** | Color for countdown numbers |
| **Accent Color** | Color for labels, progress bar, and event name |
| **Background Color** | Widget background color |
| **Transparency** | Background transparency (0-100%) |

---

## Layout

### Horizontal

- **S** (840x344): large countdown numbers with separators, doubled sizing
- **M** (840x696): centered countdown with event label and target date
- **L** (1688x696): same as M with more horizontal space
- **XL** (2536x696): same as L

### Vertical (Portrait)

- **S** (696x416): compact horizontal countdown without separators
- **M** (696x840): horizontal countdown with unit labels
- **L** (696x1688): vertical stack with each time unit on its own line
- **XL** (696x2536): same as L with more space
