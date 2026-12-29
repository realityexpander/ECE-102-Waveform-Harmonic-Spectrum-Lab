# ECE-102 · Waveform & Harmonic Spectrum Lab

![Version 10](https://img.shields.io/badge/version-V10-093F87)
![Runs offline](https://img.shields.io/badge/runs-offline-FFDD52)
![HTML, CSS and JavaScript](https://img.shields.io/badge/HTML-CSS%20%2B%20JavaScript-172D49)

**A Simulation to explore questions like "What happens to the spectrum when you shorten a pulse?"** Start with a 1 kHz square wave and change the duty cycle from 50% to 25%. The second harmonic appears, the fourth stays missing, and the average voltage drops by half. Watch all three changes on the same screen.

**[Launch the simulator](https://realityexpander.github.io/ECE-102-Waveform-Harmonic-Spectrum-Lab/)** 

· [Download the offline HTML](https://github.com/realityexpander/ECE-102-Waveform-Harmonic-Spectrum-Lab/raw/refs/heads/main/index.html) 

· [Student Lab Guide (40-page PDF)](./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf) 

· [10 experiments](#student-experiments)

![The V10 generator drives a 1 kHz square wave. The scope compares it with a Fourier sum through H9, and the spectrum shows the odd harmonics.](./screenshots/01-simulator-overview.png)

*The yellow trace is the original signal. The cyan curve is the sum of the selected harmonics. The spectrum bars describe the original signal, even when you edit the sum.*

[Getting started](#getting-started) · [Quick experiments](#three-quick-experiments) · [Instrument tour](#instrument-tour) · [Signal flow](#how-the-simulator-works) · [Math](#mathematical-background) · [Validation](#accuracy-and-validation) · [Version history](#version-history)

## Why this lab exists

A scope shows how voltage changes over time. A spectrum analyzer shows how much of each frequency is present. Building the waveform one harmonic at a time connects the two views. Adding a filter gives those frequencies a practical consequence. You can see which ones get through and measure the ripple left on a DC output.

Chris Athanas built this lab as an ECE-102 learning project. An important part of learning by building was deciding what each instrument should report, predicting a result by hand and checking the implementation against that prediction. The student experiments use the same approach.

YouTube Intro: [#59: Basics of a Square Wave signal's harmonic content](https://youtu.be/eC36AqL5mw8)

Dev link: https://chatgpt.com/g/g-p-6b3172f7e8f88191a35ee6be054d3650-ece-102-duty-cycle-fourier-analysis-simulator/c/6b317504-c008-83ea-b15b-9682df8a0551

## Getting started

- **Online** — Open the [GitHub Pages lab](https://realityexpander.github.io/ECE-102-Waveform-Harmonic-Spectrum-Lab/) in a modern browser with JavaScript enabled.
- **Offline** — Save [`index.html`](./index.html) using GitHub’s **Download raw file** button, then open it in your browser. The simulator runs from this one file with no installation, server or build step. The guide calls the same release `index_v10.html`.

Choose **Reset all → Layout → Essentials**. Check for a 0–5 V square wave at 1 kHz, a 1 ms period and a 2.5 V DC mean.

Click any section title to fold or reopen it. **Reset all** restores the signal and circuit settings while preserving the layout. Use **Lab guide** inside the app for short instructions.

| Layout | What to investigate |
| --- | --- |
| **Essentials** | Compare the generator, oscilloscope and spectrum analyzer. |
| **Reconstruction** | Add, mute or edit harmonics and measure the resulting error. |
| **Phasors** | Follow one rotating vector and its contribution to the sum. |
| **RC lab** | Compare the filtered waveform with the gain and phase plots. |
| **PWM to DC** | Set a target voltage and measure steady-state ripple. |
| **PWM transients** | Watch startup or a duty change and compare two capacitors. |

## Three quick experiments

### 1. Find the missing harmonics

Choose **Essentials**, keep the 0–5 V pulse at 1 kHz and select **H1–20** on the analyzer. Predict the first missing bar before changing duty. Use the **33⅓%** preset for an exact third.

| Duty | DC mean | Missing orders through H20 |
| --- | ---: | --- |
| 50% | 2.500 V | H2, H4, H6, H8, H10, H12, H14, H16, H18, H20 |
| 33⅓% | 1.667 V | H3, H6, H9, H12, H15, H18 |
| 25% | 1.250 V | H4, H8, H12, H16, H20 |
| 20% | 1.000 V | H5, H10, H15, H20 |

![A 25% pulse with the empty H4 position selected. H8, H12, H16 and H20 also disappear.](./screenshots/05-duty-cycle-harmonics.png)

At 25% duty, exactly one cycle of H4 fits inside the HIGH interval. Its positive and negative contributions cancel. Try 75% next. The harmonic magnitudes stay the same while the mean rises to 3.75 V.

### 2. Build a square wave from sinusoids

Choose **Reset all → Layout → Reconstruction**. Leave **Show sum on scope** checked. Choose **DC only**, then set **N** to 1, 2, 3 and 11. N is the highest included order. H2 has zero amplitude, so moving from 1 to 2 leaves the trace unchanged.

| N | Nonzero AC terms | AC power relative to the source | RMS error |
| ---: | ---: | ---: | ---: |
| 1 | 1 | 81.06% | 1.088 V |
| 2 | 1 | 81.06% | 1.088 V |
| 3 | 2 | 90.06% | 0.788 V |
| 11 | 6 | 96.63% | 0.459 V |

![Scope and reconstruction controls at N = 11 with six nonzero harmonics and 458.9 mV RMS error.](./screenshots/06-fourier-reconstruction.png)

Zoom near a rising edge. As N increases, the region of overshoot narrows. The peak overshoot approaches about 9% of the voltage jump even as the overall RMS error falls. This is the **Gibbs phenomenon**.

### 3. Make a 1.25 V output from 5 V pulses

Choose **Reset all → Layout → PWM to DC**. Select **Steady state** and **Circuit loading → Ideal**. Use 0–5 V, 10 kΩ and 10 nF. Enter **1.25 V** in **Target DC** and click **Set duty**. The result is 25%.

| Switching frequency | Average | Minimum | Maximum | Peak-to-peak ripple |
| ---: | ---: | ---: | ---: | ---: |
| 1 kHz | 1.25 V | 0.00254 V | 4.58978 V | 4.58724 V |
| 10 kHz | 1.25 V | 0.82648 V | 1.74966 V | 0.92318 V |
| 100 kHz | 1.25 V | 1.20352 V | 1.29726 V | 0.09374 V |

![At 10 kHz the capacitor voltage rises and falls around a 1.25 V average.](./screenshots/13-pwm-to-dc.png)

Select **100 kHz → Ripple zoom**. The lower plot now shows deviations from the mean. Its zero line represents **1.25 V**. Compare the meter values before judging ripple by the apparent height of the trace.

![At 100 kHz the zoomed ripple is 93.735 mV peak to peak.](./screenshots/14-pwm-ripple.png)

## Student experiments

The [Student Lab Guide](./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf) includes illustrated instructions, predictions, printable worksheets, review questions and worked answers. Start with basic algebra and familiar voltage measurements. The guide introduces Fourier concepts through the instruments.

| Lab | Experiment | What to measure or explain | PDF pages |
| ---: | --- | --- | ---: |
| 01 | Signals on the oscilloscope | Period, voltage limits and peak-to-peak voltage | [7–8][lab1] |
| 02 | Duty cycle and pulse width | HIGH and LOW times at a fixed frequency | [9–10][lab2] |
| 03 | Average voltage and RMS voltage | Why equal averages can produce different heating | [11–12][lab3] |
| 04 | Reading a frequency spectrum | DC, the fundamental and higher harmonics | [13–14][lab4] |
| 05 | Finding the missing harmonics | Predict cancellations from the duty fraction | [15–17][lab5] |
| 06 | Rebuilding a square wave | Compare RMS error with edge overshoot | [18–19][lab6] |
| 07 | Amplitude, phase and rotating phasors | Follow H3 and change its phase | [20–22][lab7] |
| 08 | RC filters and Bode plots | Compare attenuation and phase at three frequencies | [23–25][lab8] |
| 09 | Converting PWM to DC | Trade ripple against settling time | [26–29][lab9] |
| 10 | Circuit loading and design challenge | Design a 2 V output for a 10 kΩ load | [30–32][lab10] |

**Guide navigation** — Instrument tour on pp. 3–4, terminology on pp. 5–6, formulas and glossary on pp. 33–35, review on p. 36 and solutions on pp. 37–40. If a PDF viewer opens at the cover, use the linked contents on p. 2.

## Instrument tour

Expand a section to see the controls and their readings. Each image comes from the working V10 simulator.

<details>
<summary><strong>Function generator and oscilloscope</strong> · Set the voltage range and time a pulse</summary>

![Function generator set to Pulse, 1 kHz, 25% duty, 5 V peak to peak and 2.5 V offset.](./screenshots/02-function-generator.png)

The offset sets the midpoint of the voltage limits. At 25% duty, the midpoint of 0 V and 5 V is still 2.5 V, but the source spends three quarters of each period at 0 V. Its mean is 1.25 V.

![Three 1 kHz pulses with 250 microseconds high and 750 microseconds low per cycle.](./screenshots/03-oscilloscope.png)

Compare two rising edges to measure the period. To isolate the source, clear **Show sum on scope** under **Fourier reconstruction**. Check **V/div** when comparing plots at different scales.

</details>

<details>
<summary><strong>Spectrum analyzer, inspector and harmonic table</strong> · Trace a component across three views</summary>

![Square-wave spectrum with H3 selected and gaps at even harmonics.](./screenshots/04-spectrum-analyzer.png)

Select a bar, an empty position or a table row. **Frequency** shows hertz. **Harmonic #** shows multiples of the input frequency. The vertical selector offers peak volts, percentage of H1, dBc, dBV and phase. The **DC** checkbox controls visibility only.

![Source harmonic inspector calculating the H3 peak and phase for a 25% pulse.](./screenshots/09-harmonic-inspector.png)

For a 25% duty pulse at 1 kHz, H3 is at 3 kHz with a peak near 0.7503 V and a cosine phase of −135°. Enable **Show DC + source term** to see that component with the mean restored.

![Harmonic table comparing the source, Fourier sum and filtered output through H5.](./screenshots/10-harmonic-table.png)

**Peak (V)** describes the source. **Sum peak ∠ phase** includes edits, switches and the order limit. Enable **Show output on scope** in the RC lab to reveal **RC peak ∠ phase**. A zero-amplitude term has no defined phase.

</details>

<details>
<summary><strong>Harmonic controls and rotating phasors</strong> · Change one component at a time</summary>

![H3 edited to half its original peak with a 90 degree phase advance and H7 muted.](./screenshots/07-harmonic-controls.png)

Select H3, choose **½×** and **+90°**, then mute H7. Watch the sum and RMS error change. **Clear edits** restores the component settings. **Enable all** restores muted switches. **Solo** retains DC and the selected term.

![At an input phase of 64.8 degrees the rotating H3 vector makes a negative contribution to the sum.](./screenshots/08-rotating-phasors.png)

**Play** adds harmonic orders. **Rotate** advances signal time. For a fresh square wave, set N to 5 and follow H3. Pause at 90° input phase. H1 and H5 point up while H3 points down. Add the vertical projections to the DC level to recover the instantaneous sum.

</details>

<details>
<summary><strong>RC filters and Bode plots</strong> · Compare low-pass and high-pass behavior</summary>

Set **Layout → RC lab**, select **Ideal** loading and use 10 kΩ with 10 nF. The cutoff is about **1.592 kHz**. The yellow dashed marker locates the cutoff and the ring identifies the inspected harmonic.

![Low-pass response at 1 kHz showing attenuation of 1.45 dB and a phase of −32.14 degrees.](./screenshots/11-rc-low-pass.png)

The low-pass output is across the capacitor. With ideal loading it passes the DC mean and attenuates higher frequencies.

![High-pass response at 1 kHz with the same components, showing −5.48 dB gain and +57.86 degrees of phase shift.](./screenshots/12-rc-high-pass.png)

The high-pass output is across the resistor. It blocks DC. Choose **Inspect → H1** and **Match cutoff** to calculate a new R for the selected frequency. The control disables when no supported resistance meets the requested cutoff.

</details>

<details>
<summary><strong>Startup and duty steps</strong> · Compare two capacitor values</summary>

![Capacitor starting at zero with the cursor at 100 microseconds, one time constant after startup.](./screenshots/15-transient-response.png)

Choose **Layout → PWM transients → Startup**. Set the initial voltage and use **Run** or drag the cursor. **Error** shows the fraction of the original mismatch remaining. After one time constant, about 36.8% remains.

![The 25% to 75% duty demo with solid 10 nF and dashed 20 nF traces and separate settling markers.](./screenshots/16-duty-step.png)

**Load 25% → 75% demo** sets 100 kHz, 0–5 V, 10 kΩ and ideal loading. Both outputs approach a 3.75 V mean. The comparison capacitor affects only the dashed trace.

| Capacitance | Final ripple, peak to peak | Time to 1% |
| ---: | ---: | ---: |
| 10 nF | 93.74 mV | 460.5 µs |
| 20 nF | 46.87 mV | 921.0 µs |

**Settling** compares the output with its final repeating waveform at the same point in each PWM cycle. Ripple remains after the settling marker.

</details>

<details>
<summary><strong>Circuit loading</strong> · Find the highest reachable DC output</summary>

![Divider demo with a 10 kΩ filter resistor and 10 kΩ load, giving 50% DC gain and 1.25 V average output.](./screenshots/17-circuit-loading.png)

In **PWM to DC**, open **Circuit loading → Divider demo**. At 50% duty the ideal average is 2.5 V. Connecting the equal load halves that to 1.25 V and doubles the cutoff to 3.183 kHz. Even at 100% duty, this divider delivers at most 2.5 V. Enter 3 V in **Target DC** to see the limit.

**Set RL = R** copies the present filter resistance once. **Open load** disconnects the load. **50 Ω / 1 MΩ** models a source driving a high-resistance instrument through the filter.

</details>

## Available waveforms

| Generator choice | Try this |
| --- | --- |
| Sine | Identify a single AC component and any DC offset. |
| Square | Find the odd harmonics at 50% duty. |
| Pulse | Vary duty to move the spectral zeros. |
| Triangle | Compare the decay of odd harmonics with a square wave at 50% symmetry. |
| Saw up | Inspect the sequence of integer harmonics. |
| Saw down | Compare phase with the rising sawtooth. |
| Trapezoid | Observe how finite edge times affect high-frequency content. |
| Half-wave | Identify the DC term, fundamental and even harmonics after rectification. |
| Full-wave | Find the first AC component at twice the input frequency. |

## How the simulator works

```mermaid
flowchart TD
    G[Function generator] --> S[Original scope trace]
    G --> F[Fourier coefficients]
    F --> A[Spectrum and inspector]
    F --> M[Order limit, edits and switches]
    M --> R[Reconstructed sum]
    R --> V[Rotating phasors]
    R --> C[RC filter and Bode plots]
    R --> S2[Sum on scope]
    C --> S3[Filtered sum on scope]
    G -->|Rectangular input| P[PWM low-pass solution]
    L[Shared R, C, Rs and RL] --> C
    L --> P
    P --> D[Mean and ripple]
    P --> T[Startup and duty steps]
```

There are two ways to study a filtered pulse.

- **RC lab** applies the selected transfer function to each enabled term of the finite Fourier sum. Editing H3 or changing N changes this output.
- **PWM to DC** solves the low-pass charge and discharge intervals directly from the rectangular source. Each cycle starts at the rising edge. Generator phase, harmonic edits and the RC lab’s high-pass selection do not change this calculation.

To compare them, select low-pass, clear edits, enable all harmonics and increase N. Compare the two steady-state means first. Then look near the switching edges, where a finite sum has the most difficulty following the pulse.

## Mathematical background

### Timing, average and heating

Let $f_0$ be the source frequency, $T$ the period and $D$ the fraction of time spent at the high voltage $V_H$. Use 0.25 for 25%. The low voltage is $V_L$.

```math
T = \frac{1}{f_0}, \qquad D = \frac{t_{\mathrm{on}}}{T}, \qquad t_{\mathrm{off}} = (1-D)T
```

```math
V_{\mathrm{avg}}=V_L+D(V_H-V_L), \qquad V_{\mathrm{RMS}}=\sqrt{DV_H^2+(1-D)V_L^2}
```

A 0–5 V square wave has a mean of 2.5 V and a total RMS voltage of 3.536 V. Across 100 Ω, its average power is $V_{\mathrm{RMS}}^2/R=125$ mW. A constant 2.5 V delivers 62.5 mW.

### Harmonic cancellation and reconstruction

For a rectangular pulse with $V_{\mathrm{pp}}=V_H-V_L$, the peak voltage of harmonic $n$ is

```math
A_n = \frac{2V_{\mathrm{pp}}}{\pi n}\left|\sin(\pi nD)\right|,\qquad f_n=n f_0,\qquad n=1,2,\ldots
```

The peak vanishes when $nD$ is an integer. For a duty fraction $p/q$ in lowest terms, every multiple of $q$ disappears.

```math
S_N(t)=V_{\mathrm{avg}}+\sum_{n=1}^{N}B_n\cos(2\pi n f_0t+\theta_n)
```

$B_n$ and $\theta_n$ are the peak and cosine phase after edits. Muted terms have $B_n=0$. The display uses degrees. Use radians in the equation. A phase edit can change the waveform while preserving AC power. Amplifying a component can raise the power ratio above 100%.

### Loaded RC filters

$R_s$ is the source resistance, $R$ the filter resistor and $R_L$ the load across the output. The parallel combination $A\parallel B$ equals $AB/(A+B)$. Let $R_p=R\parallel R_L$.

| Circuit | Passband gain $K$ | Resistance seen by C |
| --- | --- | --- |
| Low-pass | $R_L/(R_s+R+R_L)$ | $(R_s+R)\parallel R_L$ |
| High-pass | $R_p/(R_s+R_p)$ | $R_s+R_p$ |

With zero source resistance and an open load, both circuits have $K=1$ and $R_{\mathrm{th}}=R$. For either circuit,

```math
\tau=R_{\mathrm{th}}C,\qquad f_c=\frac{1}{2\pi\tau},\qquad x=\frac{f}{f_c}
```

```math
H_{\mathrm{LP}}(f)=\frac{K}{1+jx},\qquad H_{\mathrm{HP}}(f)=\frac{Kjx}{1+jx}
```

At cutoff the magnitude is $K/\sqrt{2}$. The gain is 3.01 dB below the passband. Low-pass phase is −45° and high-pass phase is +45°.

### PWM ripple and settling

The low-pass mean is $K V_{\mathrm{avg}}$. Define $a$ and $b$ as the fractions of the voltage difference remaining after HIGH and LOW. The exact periodic ripple is

```math
a=e^{-DT/\tau}, \qquad b=e^{-(1-D)T/\tau}, \qquad V_{\mathrm{ripple,pp}}=K(V_H-V_L)\frac{(1-a)(1-b)}{1-ab}
```

For startup or a duty change, let $e(t)$ be the difference from the final periodic solution. With nonzero initial error, the time to a remaining fraction $\varepsilon$ is

```math
e(t)=e(0)e^{-t/\tau}, \qquad t_s=-\tau\ln(\varepsilon), \qquad t_{1\%}\approx4.605\tau
```

If the initial error is zero, the output is already on its final waveform.

## Implementation

- **Single-file application.** HTML, CSS and JavaScript live in [`index.html`](./index.html). The simulator draws plots with Canvas and circuit diagrams with inline SVG. It has no runtime package dependencies.
- **Signal model.** Analytic Fourier coefficients describe the selected waveform. The spectrum limit ranges from 5 to 1,000 harmonic orders. RMS error accounts for the omitted source energy beyond the displayed orders.
- **Numerical stability.** The PWM calculation uses `Math.expm1` for small exponential differences and computes ripple separately from the DC level. When pulses are too dense to draw individually, the transient view displays a ripple envelope.
- **Local preferences.** When browser storage is available, the app remembers section visibility and the selected PWM view. Keep a separate record of circuit values and readings for each experiment.

## Accuracy and validation

V10 was checked against independent calculations for sinusoidal filter response, periodic capacitor charging and switching transients. The tests compared low-pass and high-pass gain and phase across 2,400 cases, 1,008 steady-state PWM cases, 24,000 transient voltage samples and 1,080 additional loaded transient samples. The offline interface was exercised in Chromium at desktop and mobile widths.

<details>
<summary><strong>Lab 10 spoiler</strong> · Check one design against all three limits</summary>

Choose **PWM to DC → Steady state**. Set 0–5 V at 100 kHz, a 50 Ω source and a 10 kΩ load. Use R = 4.7 kΩ and C = 47 nF. Enter 2 V under **Target DC**, then click **Set duty**. For settling, switch to **Startup** with 0 V initial voltage and 1% tolerance.

| Quantity | Requirement | V10 result |
| --- | ---: | ---: |
| Mean voltage | 2.000 V | 2.000 V at 59% duty |
| Peak-to-peak ripple | ≤ 100 mV | 54.17 mV |
| Settling time | ≤ 2 ms | 0.697 ms |

The effective resistance is about 3.220 kΩ. Multiplying by 47 nF gives a time constant of 151.36 µs. Multiplying by 4.605 gives about 697 µs, matching the startup reading. See page 40 of the [guide](./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf) for the full solution.

</details>

### Model limits

The circuit model uses ideal components with the specified source and load resistances. It omits component tolerances, parasitic inductance, capacitor ESR, noise and driver current limits. PWM calculations assume rectangular switching. The analyzer shows discrete harmonics of the generated periodic signal. It does not acquire samples from physical instruments.

## Accessibility and controls

| Action | Control |
| --- | --- |
| Reduce screen clutter | Choose a layout or select a section heading to fold it. |
| Read a plotted value | Hover or tap the chart. Use the numerical table for precise harmonic values. |
| Zoom and pan | Use the wheel or **+** and **−**. Drag to pan. With the chart focused, use the arrow keys. |
| Restore a scope or spectrum view | Choose **Auto** or press **Home** on the focused chart. |
| Step through the Bode plot | Focus the plot and use **←** or **→** to select harmonic orders. |
| Control phasor or transient playback | Focus the relevant chart. Use **Space** to run or pause and **←** or **→** to step. |

High-contrast traces, solid and dashed lines, numerical readings and labeled harmonic switches give several ways to distinguish signals. On narrow screens, the panels stack vertically. The PDF includes printable tables for recording results.

## Repository files

| Path | Purpose |
| --- | --- |
| [`index.html`](./index.html) | Standalone V10 application and GitHub Pages entry point |
| [`README.md`](./README.md) | Quick experiments, instrument tour and technical reference |
| [`ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf`](./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf) | Ten experiments, reference sheets and answer key |
| [`screenshots/`](./screenshots/) | Seventeen operational PNGs used in this README |

## Version history

| Version | Main additions |
| --- | --- |
| V1 | Function generator, oscilloscope, spectrum analyzer and harmonic table |
| V2 | Harmonic inspector and selected component overlay |
| V3 | Fourier reconstruction, order playback and error measurements |
| V4 | Individual harmonic switches and group controls |
| V5 | Peak amplitude and phase editing |
| V6 | Rotating phasors and synchronized waveform display |
| V7 | Collapsible layouts, RC filters and Bode plots |
| V8 | PWM average output, target duty and steady-state ripple |
| V9 | Capacitor startup, duty steps and settling comparisons |
| V10 | Source and load resistance, voltage division and loaded filter response |

## Author and license

**[Chris Athanas](https://github.com/realityexpander)** · Electrical engineering student · Midlands Technical College

Developed with AI assistance for implementation, numerical checks and documentation. The learning goal was to connect hand calculations with the behavior of each virtual instrument.

© 2026 Chris Athanas. No open-source license has been specified.

[Back to the simulator](https://realityexpander.github.io/ECE-102-Waveform-Harmonic-Spectrum-Lab/)

[lab1]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=7
[lab2]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=9
[lab3]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=11
[lab4]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=13
[lab5]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=15
[lab6]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=18
[lab7]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=20
[lab8]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=23
[lab9]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=26
[lab10]: ./ECE-102-Duty-Cycle-Fourier-Analysis-Student-Guide.pdf#page=30
