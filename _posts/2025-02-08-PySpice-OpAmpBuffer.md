---
title: "PySpice in Jupyter: op-amp buffer simulation"
date: 2025-02-08 00:00:00 -0500
categories: [electronics]
tags: [electronics, python, pyspice, jupyter]
image:
  path: /assets/img/pyspice/opamp-buffer.png
  alt: PySpice simulation of a uA741 voltage follower at 2 kHz, output tracking the 0.5 V input
description: Simulate a μA741 op-amp voltage follower with PySpice in a Jupyter notebook, with a slider for the input frequency.
---

### Simple buffer

A voltage follower: the μA741 output is tied straight back to its inverting input, so the gain is 1.
The slider sets the input frequency. Across the whole range the output follows the input: with a 0.5 V
signal the 741's slew rate only becomes a limit above roughly 150 kHz.

What you need:

- [ngspice](https://ngspice.sourceforge.io/) and `pip install PySpice ipywidgets matplotlib`
- The μA741 SPICE model, [`uA741.lib`](https://github.com/vim4all/Jupyter_workshop/blob/main/spice/uA741.lib), saved next to the notebook

The steps in the code:

1. **Input signal:** a 0.5 V sine wave at the frequency you pick, from 1 to 15 kHz.
2. **Circuit:** ±15 V supplies, the op-amp, a 0 Ω feedback resistor and a 1 MΩ load.
3. **Simulator:** a transient analysis over 4 ms in 0.1 µs steps.
4. **Plots:** the input and output voltages.

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Cursor
import ipywidgets as widgets
from ipywidgets import interactive
from IPython.display import display

from PySpice.Spice.Netlist import Circuit
from PySpice.Unit import *


def g(F_sb):
    ## Circuit Netlist
    circuit = Circuit('Op-amp circuits - Example 1 Non-inverting op-amp Amplifier')
    circuit.include("uA741.lib")

    # Define amplitude and frequency of input sinusoid
    amp = 0.5@u_V
    # Define transient simulation step time and stop time
    steptime = 0.1@u_us
    finaltime = 0.004

    # Input signal
    circuit.SinusoidalVoltageSource('in', 'v+', circuit.gnd, amplitude=amp, frequency=F_sb@u_kHz)

    # Power supply for the op-amp
    circuit.V(2, '+Vcc', circuit.gnd, 15@u_V)
    circuit.V(3, '-Vcc', circuit.gnd, -15@u_V)
    # Op-amp
    circuit.X(1, 'uA741', 'v+', 'v-', '+Vcc', '-Vcc', 'out')

    circuit.R(1, 'v-', 'out',        0@u_kΩ)
    circuit.R('L', 'out', circuit.gnd, 1000@u_kΩ)

    ## Simulation: Transient Analysis
    simulator = circuit.simulator(temperature=25, nominal_temperature=25)
    analysis = simulator.transient(step_time=steptime, end_time=finaltime)
    # Plain NumPy arrays: newer matplotlib cannot plot PySpice's unit-aware waveforms directly
    t = np.array(analysis.time)

    # PLOTTING COMMANDS
    figure, (axe1, axe2) = plt.subplots(2, 1, figsize=(10, 7))

    axe1.set_xlabel('Time [s]')
    axe1.set_ylabel('Input voltage [V]')
    axe1.grid()
    axe1.plot(t, np.array(analysis['v+']))
    axe1.legend(('Input',), loc=(.05, .1))
    cursor = Cursor(axe1, useblit=True, color='red', linewidth=1)

    axe2.set_xlabel('Time [s]')
    axe2.set_ylabel('Output voltage [V]')
    axe2.grid()
    axe2.plot(t, np.array(analysis['out']))
    axe2.legend(('Output',), loc=(.05, .1))
    cursor = Cursor(axe2, useblit=True, color='red', linewidth=1)

    figure.tight_layout()
    plt.show()

w = interactive(g,
                {'manual': True},
                F_sb=widgets.IntSlider(min=1, max=15, step=1, value=15, description='$F_{in}, [kHz]$')
               )
display(w)
```

More circuits like this one, ready to run in Binder, are in my
[Jupyter workshop](https://github.com/vim4all/Jupyter_workshop) on online Python tools for teaching electronics.
