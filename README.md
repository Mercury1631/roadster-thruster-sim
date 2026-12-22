# Roadster Thruster Sim

A browser-based rigid-body simulator of a roadster fitted with twelve cold-gas thrusters: four at the rear, four lift jets underneath and four on the sides. Keyframe each thruster's power on a timeline, or take the car for a drive, and watch it respond.

**Play it in your browser:** https://mercury1631.github.io/roadster-thruster-sim/

<img width="501" height="409" alt="Screenshot 2026-12-21 at 19 43 50" src="https://github.com/user-attachments/assets/86421260-f166-424c-ae2c-fa293f252e9e" />

## Features

- Rigid-body physics for the car, with thrust, tyre contact and a cold-gas tank model (pressure and gas reserve)
- Detailed roadster model with a full cabin, opening doors and a folding rear wing
- Timeline editor with per-thruster keyframes or clip-style bars, in frames or seconds, and starter sequences: Launch, Hover, Roll, Inversion ramp and Jet check
- Select and edit several thrusters at once
- Save your own sequences in the browser
- Drive mode, with an optional hover
- Obstacles to jump over: crate, barrier, wall, barrel and bus
- Adjustable tank pressure and capacity, with a reset to default
- Hold to test and Solo, for checking a single thruster
- Three settings: Grid studio, Night runway and Inversion ramp
- Telemetry for speed, altitude, acceleration, forces, moments and tyre loads
- Ray-marched volumetric plumes with physics-based Mach diamonds, a wall jet where the plume meets the ground, flow speed that scales with thrust, and a gradual RCS-style fade at cutoff. Plumes splash on obstacles, or can be switched to simple lines that show thrust

## Running it locally

The whole simulator is one self-contained file. Download `index.html` and open it in a recent browser with WebGL2 support.

## Credits

Built with [three.js](https://threejs.org) (MIT licence), which is bundled inside the page.

An unofficial fan project, not affiliated with Tesla or SpaceX.
