# Efit User Manual

Efit is an IDL program that determines the detector geometry and crystal orientation of EBSD patterns. It simulates patterns from an EMsoft master pattern and adjusts the parameters until they match your experimental patterns.

It works in two modes:

- **Single pattern:** fits one pattern center (PC) and one orientation.
- **Three patterns:** fits three patterns from the same scan together, using one shared PC and three orientations. The scan geometry links the PCs of the three patterns.

## Contents

1. [Quick start](#1-quick-start)
2. [Requirements and starting Efit](#2-requirements-and-starting-efit)
3. [Preparing your data](#3-preparing-your-data)
4. [The windows](#4-the-windows)
5. [Parameters and conventions](#5-parameters-and-conventions)
6. [Finding a starting point](#6-finding-a-starting-point)
7. [Fit criteria](#7-fit-criteria)
8. [Fitting](#8-fitting)
9. [Saving results](#9-saving-results)
10. [Worked example](#10-worked-example)
11. [Troubleshooting](#11-troubleshooting)
12. [Known limitations](#12-known-limitations)

---

## 1. Quick start

**Press Enter after typing in any field.** Efit ignores a typed value until you do.

1. Start IDL in the `code` folder, then type `.compile Efit` and `Efit`.
2. Click **Load** next to *Pattern 1* and choose your pattern.
3. Click **Load master file** and choose the EMsoft master pattern (`.h5`).
4. Set the **Scintillator Pixel Size**, then enter starting values for the distance, pcx, pcy, detector tilt and Euler angles.
5. For three patterns: select **three patterns**, load patterns 2 and 3, enter each pattern's **i** and **j** and the scan steps, and enter starting Euler angles for each pattern using **Euler angles of pattern 1 / 2 / 3**.
6. Click **Compute** and check that the simulated bands lie close to the experimental ones.
7. Set **Fit criterion** to **band only**.
8. Click **Start Joint LM Fit**, leaving *coarse cycles* at 3.
9. Copy the results from the message area, then click **Create 5.2 NML file** or **Create 6.0 NML file**.

---

## 2. Requirements and starting Efit

You need:

- **IDL.** Efit was tested with IDL 9.3 on macOS.
- **The EMsoft library** (`libEMsoftLib.dylib` on macOS, `.so` on Linux). Efit looks in the folder given by `EMsoftLibraryLocation` in `~/.config/EMsoft/EMsoftConfig.json`.
- **An EMsoft master pattern file** (EBSD or TKD) for your material and beam voltage. The tests used a file generated with EMsoft 5.0.

To start:

```
cd /Volumes/Drive2/Files/EBSDfit/code
/Applications/NV5/idl93/bin/idl
```

```
IDL> .compile Efit
IDL> Efit
```

After any change to the code, quit and restart IDL.

---

## 3. Preparing your data

| Item | What Efit needs |
|---|---|
| Patterns | JPEG, TIFF or BMP. If the image is RGB, only one color plane is used. Lossless formats are preferable. |
| Pattern size | Taken from pattern 1. Patterns 2 and 3 must be the same size. |
| Pixel size | Detector pixel size in µm, *for the patterns as saved*. With 2×2 binning, use twice the physical size. |
| Sample tilt | Read from the master pattern file; it cannot be changed in Efit. |
| Detector tilt | In degrees. |
| Scan position (three patterns) | Column *i* and row *j* of each pattern, plus the scan steps in µm. |

For three patterns, choose points **far apart in the scan**, with different orientations.

---

## 4. The windows

### Main window

| Section | Contents |
|---|---|
| **Data Files** | Pattern and master file loading, scan positions (*i*, *j*), scan steps, single/three pattern mode, **Quit** |
| **Non-refinable Parameters** | Pixel size, pattern size (read-only), beam current, dwell time, *Inverse Gaussian*, *Circular Mask* |
| **Refinable Parameters** | One row for each of the nine fit parameters |
| **Image options** (right) | Pattern selector, hipass filter, linear ramp subtraction |
| **Fit controls** (right) | Fit criterion, fit mode, fit buttons, NML buttons |
| **Bottom** | x\*, y\*, z\* and the message area, where results are printed |

Each row of the refinable table has:

- **Value:** the current value.
- **Stepsize:** the initial step for the simplex fits. The LM stage uses its own steps.
- **Refine?:** whether the fit may change this parameter.
- **+ / −:** change the value by the **Manual stepsize** and recompute the pattern.

**Fit mode** sets the *Refine?* flags for you:

| Fit mode | Flags set to Yes |
|---|---|
| free | none when you switch to it; choose your own |
| detector | Scintillator Distance, pcx, pcy |
| orientation | the three Euler angles |

### Pattern Display Panel

Shows the pattern, or all three side by side, with a cross at each PC. **Save** writes the displayed image to a file.

### Display Control Panel

| Option | Shows |
|---|---|
| Experimental / Simulated Pattern | one of the two |
| Difference Pattern | absolute difference |
| Overlap Pattern | sum |
| Color Overlap | experimental in red, simulated in cyan; matching areas look gray |
| Flicker | alternates between the two (switched to Color Overlap when a fit starts) |

### Detector Navigator Panel

Rotates the simulated crystal in the detector frame: **UP, DOWN, LEFT, RIGHT, CW, CCW**. **ZERO** sets all Euler angles to zero. Set the rotation step in degrees at the bottom.

---

## 5. Parameters and conventions

### Refinable parameters

| Name in Efit | Symbol | Unit | Meaning |
|---|---|---|---|
| Scintillator Distance | L | µm | distance from sample to detector |
| Sample omega angle | ω | degrees | sample rotation, usually 0 |
| Detector pcx, pcy | xpc, ypc | pixels | PC measured **from the detector center** (EMsoft convention) |
| Intensity Gamma value | γ | – | gamma correction of the simulated pattern |
| Euler phi1, Phi, phi2 | φ₁, Φ, φ₂ | degrees | orientation |
| Detector tilt angle | θ | degrees | detector tilt |

### x\*, y\*, z\*

With N<sub>x</sub> × N<sub>y</sub> pixels of size δ:

- x\* = (N<sub>x</sub>/2 + xpc) / N<sub>x</sub>
- y\* = (N<sub>y</sub>/2 + ypc) / N<sub>x</sub>
- z\* = L / (N<sub>x</sub> δ)

All three are scaled by the pattern *width*. In three-pattern mode they refer to the selected pattern.

### How the three PCs are linked

The PC in the table belongs to **pattern 1**. For pattern *k*:

- xpc<sub>k</sub> = xpc₁ + D<sub>h</sub> / δ
- ypc<sub>k</sub> = ypc₁ − D<sub>v</sub> cos α / δ
- L<sub>k</sub> = L₁ − D<sub>v</sub> sin α

where

- D<sub>h</sub> = (i<sub>k</sub> − i₁) × scan step i
- D<sub>v</sub> = (j<sub>k</sub> − j₁) × scan step j
- α = 90° − sample tilt + detector tilt

*i* counts columns from left to right and *j* counts rows from top to bottom; the upper left point is (1,1). **If your scan runs in another direction, convert the coordinates first.** Otherwise the three-pattern fit will be wrong.

---

## 6. Finding a starting point

The fits need a reasonable start. In tests, they converged from errors of about **2–4° in orientation, 3 pixels in pcx and pcy, and 300 µm in L**. Larger errors haven't been tested.

1. Enter the PC and Euler angles from your vendor software, **converted to the EMsoft convention**.
2. Click **Compute** and select **Color Overlap**.
3. Adjust with the navigator or the **+** and **−** buttons until the main bands nearly coincide.
4. In three-pattern mode, repeat step 3 for each pattern, choosing it with **Euler angles of pattern**.

The **+** and **−** buttons for pcx and pcy also rotate the crystal so that the bands stay roughly in place. Typing a pcx or pcy value does not.

---

## 7. Fit criteria

| Criterion | Use it for | Notes |
|---|---|---|
| **band only** | final fits | Removes the smooth background from both patterns. Most accurate, but has almost no signal far from the solution. |
| **dot product** | coarse fits | Works from farther away. The background biases the PC, by about 0.6 px in ypc and 12 µm in L in one test. |
| **mutual info** | alternative | Not available for the joint LM fit. |

**Background width** is the smoothing width, in pixels, for *band only*. The default, 0, chooses about 1/12 of the pattern size (41 px for 480 × 480).

### What is a good similarity?

Only compare values for the same criterion and settings.

- **band only:** the synthetic test patterns reach 0.985–0.989. Expect less from experimental patterns. A value near zero means the bands don't match.
- **dot product:** a high value proves little. Even unrelated orientations can give 0.987.

Always check the match by eye as well.

### Image options

| Option | Effect on the fit |
|---|---|
| Hipass filter, Linear ramp subtraction | Applied to the **simulated pattern only**. Leave both Off. Ramp subtraction gave poor results in tests. |
| Inverse Gaussian | Gives the pattern center less weight. |
| Circular Mask | Affects *band only* fits and the display; has no effect on the dot product or mutual information. |

---

## 8. Fitting

### Which fit to use

| Button | Method | Parameters changed | Best for |
|---|---|---|---|
| **Start Joint LM Fit** | Levenberg–Marquardt | PC and orientations together | **most cases** |
| **Start Alternating Fit** | simplex | orientations, then PC, repeated | a slower alternative |
| **Start Fit** | simplex | those set to *Refine?* = Yes | refining orientation only |
| **Start Constrained Fit** | simplex | detector parameters set to Yes; orientation follows | refining PC only |

*Simplex* is the Nelder–Mead method. To stop any fit, click **ABORT FIT**. Simplex fits keep the best values so far, and the LM stage keeps its last completed iteration.

### Joint LM fit (recommended)

1. Select **band only**.
2. Set **coarse cycles**:
   - **3** (default) when starting from approximate values.
   - **0** when starting from a good fit. The coarse stage uses the dot product and can pull a good PC away.
3. Click **Start Joint LM Fit**.

Check the first lines in the message area. For a typical three-pattern fit they should say **12 free parameters** (L, xpc, ypc and nine Euler angles); for one pattern, **6**.

The LM and alternating fits choose parameters as follows:

- **No detector parameter flagged:** L, pcx and pcy are refined.
- **No Euler angle flagged:** all three are refined.
- **Otherwise:** your flags are used. In three-pattern mode, Euler flags apply to all three patterns.

At the end, Efit prints why the fit stopped:

| Message | Meaning |
|---|---|
| converged (...) | finished normally |
| maximum number of iterations reached | click the button again with *coarse cycles* = 0, or increase *max iter* |
| failed | starting values restored; improve the starting point |

The ± values are formal uncertainties. Neighboring pixels aren't independent, so treat them as indicative only. **± 0.0000 means that the parameter was held fixed.**

### Alternating fit

Each cycle fits the orientations and then the PC, compensating for the apparent rotation that a PC change causes. It stops when:

- a cycle improves the similarity by less than **tol** (default 1e-6), or
- it reaches **max cycles** (default 20).

A final orientation fit follows.

### Typical times

480 × 480 pixels, *band only*, from a perturbed start:

| Fit | Three patterns | One pattern |
|---|---|---|
| Joint LM with 3 coarse cycles | 4–6 min | 30 s |
| Alternating | 35 min | 4–5 min |

### Other parameters

Normally, leave ω, γ and θ at *Refine?* = No and set them to known values.

---

## 9. Saving results

**Fitted values.** Copy the PC and Euler angles from the message area. The table shows only two decimals.

**EMsoft name list file.** Click **Compute** once to enable these buttons:

| Button | File | For |
|---|---|---|
| Create 5.2 NML file | `efit_EMEBSDDI.nml` | EMsoft 5.2 |
| Create 6.0 NML file | `efit_EMDI.nml` | EMsoftOO 6.0 |

The file is written to the **master pattern's folder** and overwrites any earlier one. Before using it:

- Set the fields Efit doesn't know, such as `exptfile`, `inputtype`, `datafile`, `ROI`, `stepx`, `stepy` and `nthreads`.
- Check the path in `masterfile`; Efit writes the file name only.
- Euler angles are not included. In three-pattern mode the PC is that of pattern 1.

**Settings.** **Quit** saves settings to `~/.idl/emsoft/vmapps/Efitgui.prefs`, so use it rather than closing the window. Delete that file to return to the defaults.

- **Saved:** PC, Euler angles, γ, θ, pixel size, scan positions and steps, step sizes, window positions. Most values are rounded to two decimals.
- **Not saved:** loaded files, *Refine?* flags, fit criterion and other fit settings. Set these again each session.

---

## 10. Worked example

The `testdata` folder has three synthetic aluminum patterns with known answers.

1. Start Efit. Load `p1.jpeg` as pattern 1, then load `Al-master-15kV.h5`.
2. Select **three patterns**, then load `p2.jpeg` and `p3.jpeg`.
3. Set the pixel size to **50**, scan step i to **2** and scan step j to **1**.
4. Enter the positions and starting Euler angles:

   | Pattern | i | j | Start φ₁, Φ, φ₂ | True φ₁, Φ, φ₂ |
   |---|---|---|---|---|
   | 1 | 10 | 10 | 38.90, 47.75, 57.80 | 40, 50, 60 |
   | 2 | 785 | 12 | 43.07, 29.55, 14.72 | 45, 30, 15 |
   | 3 | 15 | 575 | 76.81, 47.75, 25.49 | 75, 50, 25 |

5. Enter the other starting values:

   | Parameter | Start | True |
   |---|---|---|
   | Scintillator Distance | 15300 | 15000 |
   | Detector pcx | −7 | −10 |
   | Detector pcy | 97 | 100 |
   | Gamma | 0.30 | – |
   | Detector tilt | 10 | 10 |
   | Omega | 0 | 0 |

6. Make sure *Hipass filter*, *Linear ramp subtraction*, *Inverse Gaussian* and *Circular Mask* are **Off**.
7. Select **band only**, set *coarse cycles* to 3 and click **Start Joint LM Fit**.

You should get a similarity of about **0.989** and something very close to:

| | xpc | ypc | L |
|---|---|---|---|
| Fit | −9.992 | 99.990 | 15000.20 |
| True | −10 | 100 | 15000 |

In the test run, orientations were within 0.003° of the true values. An equivalent set of Euler angles related by crystal symmetry is also correct.

---

## 11. Troubleshooting

| Problem | What to do |
|---|---|
| A typed value has no effect | Press **Enter** in the field, then click **Compute**. |
| Fit buttons are grayed out | Load pattern 1, then the master file. |
| NML buttons are grayed out | Click **Compute**. |
| Patterns 2 and 3 won't load | Load pattern 1 first. All must be the same size. |
| IDL error about `EMsoftConfig.json` or `call_external` | Check `EMsoftLibraryLocation` ([section 2](#2-requirements-and-starting-efit)). |
| PC doesn't change during an LM fit | Check the list of refined parameters. If only some detector parameters are flagged, the others stay fixed. |
| "mutual information is not a least-squares criterion" | Select *dot product* or *band only*. |
| *band only* similarity stays low | The start is probably too far away. Improve it ([section 6](#6-finding-a-starting-point)) or use more coarse cycles. |
| Good single-pattern fits, poor three-pattern fit | Check *i*, *j*, the scan steps and their directions, pixel size and detector tilt. |
| Bands look mirrored or upside down | Check the pattern file's orientation and the master pattern. |
| Pattern window was closed | Reload pattern 1, or switch pattern mode after reloading. |
| PC is good but gets worse in the LM fit | Set *coarse cycles* to 0 and use *band only*. |

---

## 12. Known limitations

- **Not yet tested on experimental patterns.** The accuracies and times in this manual come from synthetic patterns.
- **Pressing Enter in a value field rounds it** to the two decimals shown. Avoid this after a fit.
- **Load the master file before using + / −** or changing the pixel size, beam current or dwell time. These recompute the pattern immediately.
- **Color images are saved in grayscale** by the display panel's **Save** button.
