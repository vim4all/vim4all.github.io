---
title: PySpice diode bridge rectifier simulation in Jupyter
date: 2025-02-14 00:00:00 -0500
categories: [electronics]
tags: [electronics, python, pyspice, jupyter]
math: true
image:
  path: /assets/img/pyspice/diode-rectifier.png
  alt: PySpice simulation of a diode bridge rectifier, 315 V input sine and smoothed output with about 28 V ripple
description: Simulate a full-wave diode bridge rectifier with PySpice in Jupyter, with sliders for the load resistance, smoothing capacitor and input frequency.
---

## Interactive Simulation of a Diode Rectifier Circuit

This Python script uses **PySpice** to simulate a **diode bridge rectifier** with user-adjustable parameters for load resistance $$R_1$$, capacitance $$C_1$$, and input frequency $$F$$.

### 🔹 Key Features
- ✅ **Full-Wave Rectifier Simulation** using four 1N4007 diodes.
- ✅ **Interactive Sliders** to adjust $$R_1$$, $$C_1$$, and $$F$$.
- ✅ **Voltage Plots** displaying both input and output waveforms.

### 🛠 How It Works
- The AC input is a sinusoidal voltage source.
- The rectifier converts the AC voltage to DC.
- A capacitor smooths the output voltage.
- The interactive UI lets you tune the circuit parameters and rerun the simulation.

Adjust the values and observe how they impact the rectified output! 📈🔍

The capacitor discharges into the load between the peaks, so the output ripple is roughly

$$
\Delta V \approx \frac{V_{peak}}{2 F R_1 C_1}
$$

With the default values ($$V_{peak} = 315\ \text{V}$$, $$F = 5\ \text{Hz}$$, $$R_1 = 20\ \text{k}\Omega$$, $$C_1 = 45\ \mu\text{F}$$) that gives about 35 V. The simulation shows about 28 V: the formula assumes the capacitor discharges
for the whole half-period, so it slightly overestimates the ripple.

### What you need

- [ngspice](https://ngspice.sourceforge.io/) and `pip install PySpice ipywidgets matplotlib`
- The 1N4007 SPICE model, [`1N4007.mod`](https://github.com/vim4all/Lectures_Schematics_of_radio_technical-devices_in_Ukrainian/blob/main/spice/1N4007.mod), saved next to the notebook

### The code to run a diode rectifier in Jupyter

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Cursor
import ipywidgets as widgets
from ipywidgets import interactive
from IPython.display import display

from PySpice.Spice.Netlist import Circuit
from PySpice.Unit import *


def g(R1_sb, C1_sb, F_sb):
    ## Circuit Netlist
    circuit = Circuit('Diode rectifier')
    circuit.include("1N4007.mod")

    # Define transient simulation step time and stop time
    steptime = 0.0001
    finaltime = 0.5

    circuit.SinusoidalVoltageSource('Vsin', 'in1', 'in2', offset=0, amplitude=315, frequency=F_sb)  # F_sb in Hz

    circuit.D('D1', 'in1',   'out_p', model='DI_1N4007')
    circuit.D('D2', 'in2',   'out_p', model='DI_1N4007')
    circuit.D('D3', 'out_n', 'in1',   model='DI_1N4007')
    circuit.D('D4', 'out_n', 'in2',   model='DI_1N4007')

    circuit.R('R1', 'out_p', 'out_n', R1_sb@u_kΩ)
    circuit.R('R2', 'out_n', circuit.gnd, 0@u_kΩ)

    circuit.C('C1', 'out_p', 'out_n', C1_sb@u_uF)

    ## Simulation: Transient Analysis
    simulator = circuit.simulator(temperature=25, nominal_temperature=25)
    analysis = simulator.transient(step_time=steptime, end_time=finaltime)
    # Plain NumPy arrays: newer matplotlib cannot plot PySpice's unit-aware waveforms directly
    t = np.array(analysis.time)
    v_in = np.array(analysis['in1']) - np.array(analysis['in2'])
    v_out = np.array(analysis['out_p']) - np.array(analysis['out_n'])

    # PLOTTING COMMANDS
    figure, (axe1, axe2) = plt.subplots(2, 1, figsize=(10, 6))

    axe1.set_title('Input voltage')
    axe1.set_xlabel('Time [s]')
    axe1.set_ylabel('Input voltage [V]')
    axe1.grid()
    axe1.plot(t, v_in)
    axe1.legend(('Rectifier input',), loc=(.05, .1))
    cursor = Cursor(axe1, useblit=True, color='red', linewidth=1)

    axe2.set_title('Output voltage')
    axe2.set_xlabel('Time [s]')
    axe2.set_ylabel('Output voltage [V]')
    axe2.grid()
    axe2.plot(t, v_out)
    axe2.legend(('Rectifier output',), loc=(.05, .1))
    cursor = Cursor(axe2, useblit=True, color='red', linewidth=1)

    figure.tight_layout()
    plt.show()

w = interactive(g,
                {'manual': True},
                R1_sb=widgets.IntSlider(min=1, max=50, step=1, value=20, description='$R_{1}, [k\\Omega]$'),
                C1_sb=widgets.IntSlider(min=1, max=1000, step=1, value=45, description='$C_{1}, [\\mu F]$'),
                F_sb=widgets.IntSlider(min=1, max=20, step=1, value=5, description='$F, [Hz]$')
               )
display(w)
```

### Resulting interactive window

![Jupyter output: sliders for R1, C1 and F, the 315 V input sine wave and the smoothed rectifier output with about 30 V of ripple](/assets/images/2025-02-14-PySpice_DiodeRectifier.png)
_The screenshot is from the first version of the notebook, with Ukrainian plot labels. Its sliders were labelled nF and kHz, but the values were always µF and Hz._
