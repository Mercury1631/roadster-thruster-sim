# Roadster Thruster Sim

<img width="1766" height="469" alt="E49F76FF-ADC0-45EF-860F-1686E56CFAEB_1_201_a" src="https://github.com/user-attachments/assets/fb042dea-24de-487d-adcd-63d028ee047b" />

A browser-based rigid-body simulator of a roadster fitted with twelve cold-gas thrusters: four at the rear, four lift jets underneath and four on the sides. Keyframe each thruster's power on a timeline, or take the car for a drive, and watch it respond.

**Play it in your browser:** https://mercury1631.github.io/roadster-thruster-sim/

<img width="782" height="504" alt="Screenshot 2026-12-22 at 15 36 53" src="https://github.com/user-attachments/assets/3bb514c6-2957-4cae-97d6-778fe29ebf04" />

## Features

- Rigid-body physics for the car, with thrust, tyre contact and a cold-gas tank model (pressure and gas reserve)
- Detailed roadster model with a full cabin, opening doors and a folding rear wing
- Timeline editor with per-thruster keyframes or clip-style bars, in frames or seconds, and starter sequences: Launch, Hover, Roll, Inversion ramp and Jet check
- Select and edit several thrusters at once
- Cameras you can place in the scene, with Blender-style controls: move and rotate handles, G and R shortcuts, keyframes, focal length, lens shift and depth of field. A camera can track the car automatically, stay in place, or ride along with it
- Save your own sequences in the browser
- Drive mode, with an optional hover
- Obstacles to jump over: crate, barrier, wall, barrel and bus
- Adjustable tank pressure and capacity, with a reset to default
- Hold to test and Solo, for checking a single thruster
- Three settings: Grid studio, Night runway and Inversion ramp
- Telemetry for speed, altitude, acceleration, forces, moments and tyre loads
- Cold-gas plumes from a live 3D fluid simulation on the graphics chip, with physics-based Mach diamonds, clouds that build up on the floor and flow around obstacles, shadows and reflections, speed that scales with thrust, and a gradual RCS-style fade at cutoff. Slower computers fall back to a simpler plume, or switch to simple lines that show thrust

## Running it locally

The whole simulator is one self-contained file. Download `index.html` and open it in a recent browser with WebGL2 support.

## Credits

Built with [three.js](https://threejs.org) (MIT licence), which is bundled inside the page.

An unofficial fan project, not affiliated with Tesla or SpaceX.
