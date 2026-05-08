# Neon Doppler

Interactive Doppler effect visualizer — watch wavefronts from a moving source compress ahead and stretch behind.

The source emits circular waves at a fixed rest wavelength. When it moves, the effective wavelength changes in front (blue‑shift) and behind (red‑shift). Adjust source speed, wavelength, glow, and colors.

## Features

- **Moving wave source**: travels horizontally, bouncing off screen edges
- **Adjustable source speed** (negative to reverse direction)
- **Rest wavelength λ** controls emission spacing and wave speed
- **Neon glow** and multiple color schemes (cyan, magenta, fire, rainbow)
- **Burst mode**: instantly emit 10 wavefronts
- **Pause** to freeze simulation

## Physics

For a source moving at velocity *v* relative to the medium, the observed wavelength ahead and behind is:

- Ahead (compressed): λ' = λ₀ × (1 − v/c)
- Behind (stretched): λ'' = λ₀ × (1 + v/c)

where *c* is the wave speed (constant in the simulation). The circles expand at speed *c*, so the spacing between successively emitted circles directly shows the Doppler shift.

## Usage

Open `index.html` in a browser. Use the control panel on the left:

- **Wavelength λ** – distance between wavefronts when source is stationary
- **Source speed** – positive moves right, negative left; magnitude compresses/stretches pattern
- **Glow** – neon blur intensity
- **Color mode** – cyan, magenta, fire, or rainbow
- **Burst** – manually emit a wavefront cluster
- **Pause** – stop/resume animation

## Tips

- Try speeds near the wave speed to see strong compression (approaching a shock wave).
- Observe how the pattern ahead becomes tightly spaced while behind becomes sparse.
- The moving source glows; its direction flips at screen edges.

## Live

Hosted on GitHub Pages: https://kiloooai.github.io/neon-doppler/

## Source

https://github.com/Kiloooai/neon-doppler
