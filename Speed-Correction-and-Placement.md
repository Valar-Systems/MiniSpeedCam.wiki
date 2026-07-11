# Speed Correction and Placement

MiniSpeedCam measures speed with Doppler radar, and Doppler radar has one honest limitation baked into the physics: it only measures the part of a car's motion that is coming **straight at the antenna** (or straight away from it). If your unit looks at the road from an angle, every reading comes out a little low — predictably, consistently low. This page explains how big that effect is, how to place the unit so it's small, and how to use the **Speed correction** setting in the config portal to dial out what's left.

The short version: keep the angle under about 15°, drive past your own unit once with a GPS app running, and you'll be measuring within ±1%. Everything below is the detail behind that sentence.

---

## The physics in sixty seconds

A car crossing your radar beam at angle θ reads as:

```
displayed speed = true speed × cos θ
```

cos θ is 1.0 when the car drives directly along the beam and 0 when it drives straight across it. That second case is worth staring at: **a unit mounted directly across the street from the spot you care about reads roughly zero**, no matter how fast the car is going. Speed radar measures *along* the road, never *across* it.

Between those extremes, the error grows slowly at first and then quickly:

| Angle off the road | Car reads | Reading at true 30 mph | Correction factor |
|---|---|---|---|
| 5° | 0.4% low | 29.9 | 1.004 |
| 10° | 1.5% low | 29.5 | 1.015 |
| 15° | 3.4% low | 29.0 | 1.035 |
| 20° | 6.0% low | 28.2 | 1.064 |
| 25° | 9.4% low | 27.2 | 1.103 |
| 30° | 13.4% low | 26.0 | 1.155 |
| 40° | 23.4% low | 23.0 | 1.305 |

Because the angle is a property of *where you mounted the unit* — not of the car — the error is a fixed percentage for a given installation. That's what makes it correctable: one constant, applied to every reading, set once.

The **Speed correction** field (Device settings, between *Photo speed* and *Min radar signal*) is that constant. It multiplies every speed sample before anything else uses it, so your *Min speed* and *Photo speed* thresholds are always in **true road speed** — set them to the numbers you actually mean. The value is saved to flash, survives reboots, applies immediately when you hit Save, and works identically in mph and kph. It accepts **1.000 to 1.300**; the reason for those limits is at the bottom of this page.

---

## Placement: make the angle small before you correct it

The correction is a fine-tuning tool, not a rescue tool. Your job during installation is to get the angle small and *consistent*; the field cleans up the last few percent.

**The one rule:** place the unit as far **along the road** from your measurement zone as you can, and as **close to the road** (small lateral offset) as you can. The angle is set by the ratio:

| Along-road distance ÷ lateral offset | Angle | Accuracy class |
|---|---|---|
| 4 : 1 | 14° | Rated. ±1% after calibration. **Aim for this or better.** |
| 5 : 1 | 11° | Better — under 2% even uncorrected |
| 7 : 1 | 8° | Under 1% even uncorrected |
| 11 : 1 | 5° | Leave the correction at 1.000 and forget it |

Worked example: a post at the corner of a front yard, 7 m from the road centerline, measuring a spot 33 m down the street. Ratio 33 ÷ 7 = 4.7 : 1 → angle = atan(7/33) ≈ 12° → reads 2.2% low → set correction 1.022. A 30 mph car reads 29.3 uncorrected, 30.0 corrected. That is a completely normal, well-behaved install.

**Aim the horn at the spot you care about.** The measurement happens where the beam and the road overlap. If you care about speeds at a specific point (your driveway, a crosswalk), boresight the unit on that point. If you care about a stretch, aim along the road toward its far end.

**Height counts too.** The angle in the formula is the full 3-D angle, and elevation multiplies in: cos θ_total = cos θ_azimuth × cos θ_elevation. A 2–2.5 m post measuring 30 m out adds ~3° of down-angle — 0.2%, ignore it. A second-story eave measuring close-in does **not** get to ignore it: 5 m of height looking at a car 15 m away is 18° of elevation all by itself, a 5% error before any sideways angle exists. High mounts are fine for *distant* zones; they are the classic mistake for *near* ones. (If you calibrate by GPS pass, elevation error gets absorbed into your factor automatically — one more reason it's the recommended method.)

**Check the line of sight at bumper height.** The beam needs a clear path from the antenna to car-body level throughout the zone. Walk it: shrubs, fence lines, and parked vehicles between the unit and the zone will eat signal, and wind-moved foliage in the beam shows up as flickering false readings. Raise the post, trim, or shift the mount a couple of meters — whichever restores the clear line.

**Consistency beats perfection.** A stable 12° that's the same for every car is excellent — one constant fixes it exactly. A geometry where the angle *changes a lot* across the zone (very short standoff, curved road, beam raking across the street) can't be fixed by any single number. That's the real reason for the angle limits, not the size of the correction itself.

---

## Finding your correction factor

### Method 1 — GPS pass (recommended, ~10 minutes)

This measures your actual installation — angle, height, aim error, everything — in one shot.

1. Set Speed correction to **1.000** and Save.
2. Drive through the measurement zone at a steady speed (cruise control if you have it), with a **GPS speed app** on a phone, or your car's GPS-based nav speed. **Do not use the dashboard speedometer** — dashboards are deliberately calibrated to read 2–5% high, and you'll bake that error into your unit.
3. Note the speed the unit reported for the pass, and the GPS speed.
4. **Factor = GPS speed ÷ displayed speed.** Example: GPS 30.0, unit says 29.1 → 30.0 ÷ 29.1 = 1.031.
5. Repeat 2–3 times, both directions, and average. If the two directions disagree by more than ~2%, the beam isn't looking symmetrically along the road — re-check your aim before trusting either number.
6. Enter the factor, Save, and make one confirmation pass. It should now match GPS within ±1.

If the field wasn't at 1.000 when you measured: **new factor = old factor × (GPS ÷ displayed).**

### Method 2 — Tape measure or satellite map (~5 minutes, no driving)

Measure the lateral offset **d** from the unit to the middle of the lane, and the along-road distance **s** from the unit to the middle of your measurement zone. A satellite map's measure tool works fine. Then:

```
factor = √(s² + d²) ÷ s
```

Example: d = 7 m, s = 33 m → √(1089 + 49) ÷ 33 = 33.7 ÷ 33 = **1.022**. Look up the same answer in the angle table above if you prefer: atan(7/33) ≈ 12° → 1.022. This gets you within about half a percent of Method 1; the GPS pass is still worth doing once, because it also catches aim and height errors the tape measure can't see.

### Method 3 — Leave it alone

If your standoff is 11× your offset or better (angle ≤ 5°), the error is under 0.4% — smaller than the display resolution. Leave the field at 1.000.

---

## What accuracy to expect

After a GPS calibration, the remaining error comes from the angle *changing* across the zone as cars move through it, and that residual grows fast with the installation angle:

| Installation angle | Correction | Typical accuracy after calibration | Verdict |
|---|---|---|---|
| ≤ 15° | ≤ 1.035 | **±1%** (±0.3 mph at 30) | Rated envelope — aim here |
| 15–25° | ≤ 1.103 | ±1–3% | Supported; calibrate by GPS |
| 25–40° | ≤ 1.305 | ±3–9%, varies by vehicle | Accepted, discouraged — treat as trends |
| > 40° | refused | — | Re-aim the unit |

Why readings get *vehicle-dependent* at large angles: the unit keeps the strongest, cleanest reading of each pass, which comes from the far edge of where it first detects the car — and that detection edge sits farther out for a big reflective truck than for a small car. At 10° that difference moves the effective angle by a fraction of a degree and nobody notices. At 30° it's several percent between a pickup and a Miata, and no single constant covers both. The fix at that point is geometry, not a bigger number.

## Why the limits are 1.000 and 1.300

The lower limit is physics: cosine error can only make the radar read **low**. A "correction" below 1.000 would mean the unit reads high, which this geometry cannot cause — if your readings seem high, the problem is elsewhere (check against GPS, not the dashboard). The upper limit, 1.300, corresponds to a 40° installation. Past that, the constant stops meaning anything: the error varies too much across the zone and between vehicles for any single number to be honest, and the measurement itself degrades. The firmware refuses the number so the installation gets fixed instead.

---

## Troubleshooting

**Readings still low after calibrating** — Angle is probably varying across your zone: re-aim so the beam runs along the road rather than raking across it, and confirm both driving directions calibrate to the same factor.

**Readings jump around or flicker** — Something is moving in the beam path (foliage, flags) or parked vehicles are shadowing part of the zone. Clear the line of sight at bumper height.

**Readings seem high** — The correction can't cause more than +30%, and cosine physics can't cause any. Compare against a GPS app, not the dash; dashboards read high by design.

**Factor won't stick** — Values outside 1.000–1.300 are rejected and the previous value is kept. Enter a value in range and Save; power-cycle once to confirm it persisted.
