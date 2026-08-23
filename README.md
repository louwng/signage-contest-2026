# The Mood Mirror
### Seeed Studio Make a Sign — Interactive Signage Contest 2026

> A personalised restaurant welcome sign that reads arriving guests using on-device AI vision and transforms the table atmosphere before they sit down. No interaction. No apps. No staff required.

**[→ View full project documentation](https://louwng.github.io/signage-contest-2026)**

---

## What it does

The Mood Mirror uses a reCamera 2002w mounted at the restaurant entrance to classify arriving guest groups in under 2 seconds using on-device AI inference. The result updates a personalised welcome card on a 2.9" colour ePaper display at the table, while simultaneously shifting the 6x10 RGB WS2812B matrix to a mood-matched colour and animation pattern.

The table changes. The light changes. The message changes. The restaurant feels like it already knew who you were.

---

## Hardware — Bill of Materials

| # | Product | SKU | Price |
|---|---------|-----|-------|
| 19 | reCamera 2002w 64GB Open Source AI Camera | 102991897 | $58.90 |
| 8 | Seeed Studio XIAO ESP32S3 Sense | 113991115 | $13.90 |
| 1 | XIAO EN04 ePaper Board | 100075670 | $9.90 |
| 3 | 2.9" 4 Colour ePaper Display | 104990855 | $8.90 |
| 11 | 6x10 RGB WS2812B Matrix for XIAO | 104030107 | $4.99 |

**Total: $96.59 — all items from the Seeed Studio contest hardware list — $3.41 under the $100 budget**

---

## System architecture

```
Guests arrive at entrance
        ↓
reCamera 2002w (entrance, overhead mount)
  → On-device YOLO11n model classifies guest profile
  → Outputs label only — no image transmitted
        ↓  serial
XIAO ESP32S3 (table unit)
  → Looks up matching content from local JSON config
  → Pushes welcome card to ePaper via EN04 board (UART)
  → Drives RGB matrix to mood-matched colour + animation (PWM)
        ↓
2.9" Colour ePaper     +     6x10 RGB Matrix
Personalised welcome         Mood atmosphere
```

**Full pipeline: under 4 seconds · no cloud · no images stored · privacy-safe by design**

---

## The six guest profiles

| Profile | RGB atmosphere | Menu recommendation |
|---------|---------------|---------------------|
| Romantic couple | Warm amber · slow pulse | Chef's tasting menu or wine flight |
| Celebratory group | Bright warm white · shimmer | Sharing platters and cocktail list |
| Family with children | Soft rainbow · playful | Kids sharing options and family set menu |
| Business group | Cool neutral white · clean | Set lunch or quick-service option |
| Solo diner | Soft warm white · calm | Chef's counter recommendation |
| Large party | Vibrant cycling colours | Group set menu or banquet option |

---

## Innovation direction alignment

| Contest pathway | How this project addresses it |
|----------------|-------------------------------|
| AI & Intelligent Processing | On-device vision AI on reCamera NPU — no cloud, sub-2s inference |
| Dynamic & Interactive Experience | Touchless multi-sensory response — text + ambient light simultaneously |
| Functional Optimisation | Personalised service at scale without additional staffing |
| Low-power / Battery-driven | ePaper near-zero power between refreshes · USB-C powered |

---

## Privacy

The reCamera 2002w runs all inference fully on-device. No images are transmitted, stored, or sent to any cloud service. The camera outputs only a text classification label. No facial recognition is performed. No individuals are identified. Fully GDPR-compliant by design.

---

## Build guide

See the [full project documentation page](https://louwng.github.io/signage-contest-2026) for the complete step-by-step build guide including:
- Model training on SenseCraft AI
- reCamera mounting and configuration
- Table unit assembly
- XIAO ESP32S3 firmware
- JSON configuration for welcome messages
- Testing and calibration

---

## About

**Entrant:** Nico Louw  
**Location:** Cape Town, South Africa  
**Contest:** Seeed Studio Make a Sign — Interactive Signage Contest 2026  
**Category:** Table & Menu Signage · AI & Vision · Ambient Interaction  
**GitHub:** [github.com/louwng](https://github.com/louwng)

---

## GitHub Pages

This site is deployed via GitHub Pages from the `main` branch root directory.

To enable: **Settings → Pages → Deploy from branch → main → / (root) → Save**

Live at: `https://louwng.github.io/signage-contest-2026`
