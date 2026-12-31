# Ion Explorers — Ion Propulsion & Spaceflight Simulator

An interactive browser-based exploration of gridded ion propulsion, spacecraft motion and two-axis thruster pointing.

**Author:** Caleb Watkins  
**Project focus:** electric propulsion, spacecraft pointing and comparison between simulations and bench measurements.

[Open the simulator](https://cwatkinsae.github.io/Ion-Explorers/)

> The link above is the intended address after this repository is renamed to `Ion-Explorers` and GitHub Pages finishes deploying. Until then, use the existing [GitHub Pages address](https://cwatkinsae.github.io/Ion-Thruster-Mission-Sim/).

## Two connected workspaces

### Thruster: understand the engine

A dimensional side cutaway identifies six parts of a representative DC-discharge gridded ion engine:

1. **Gas feed:** neutral propellant enters through the rear inlet.
2. **Discharge plasma:** electrons from an internal cathode collide with atoms and create positive ions. Magnets help confine chamber electrons.
3. **Screen grid:** the first perforated electrode borders the plasma and is positive relative to the downstream beam.
4. **Accelerator grid:** a second, negative electrode extracts and accelerates ions through aligned apertures and suppresses electron backstreaming.
5. **Ion beam:** outgoing ions carry momentum; the spacecraft receives thrust in the opposite direction.
6. **Neutralizer:** an external cathode injects electrons into the beam downstream of both grids to balance charge and current. This does not mean every ion immediately becomes a neutral atom.

![Numbered engine cutaway with separate screen and accelerator grids and downstream neutralizer](screenshots/engine-cutaway.png)

Change propellant, beam voltage, grid gap, supplied mass flow, propellant utilization and magnetic field. The main engine readouts show thrust, exhaust speed, effective specific impulse and propellant consumed. Secondary estimates and the deeper ionization lesson are expandable.

### Mission: see what redirected thrust does

A fixed three-quarter spacecraft view shows both pitch and yaw. Side and top projections isolate their effects. Steering changes acceleration immediately while preserving existing velocity, so the trajectory bends continuously. The view includes a neutral-direction reference, thrust and velocity arrows, an actual trajectory and a separate projected path.

- Pitch and yaw controls sit close to the spacecraft animation.
- Shared engine settings change available thrust.
- Run, pause, step, reset and coast controls support exploration.
- Live time, displacement and velocity change retain the flight history.
- Mission explanations and engine chemistry remain in their respective tabs.

![Spacecraft mission view showing articulated ion engine and thrust-vector steering](screenshots/mission-steering.png)

Spacecraft body attitude is held fixed by assumption. Steering the engine is not a simulation of a freely rotating vehicle or a complete attitude-control system. The camera follows the spacecraft smoothly; visual model and arrow sizes are illustrative.

## Physics and conventions

| Quantity | Model |
| --- | --- |
| Ideal ion exit speed | vₑ = √(2qVbeam / mᵢ) |
| Thrust | F = ηᵤṁvₑ |
| Effective specific impulse | Isp = F / (ṁg₀) = ηᵤvₑ/g₀ |
| Mean grid-gap field | E ≈ (Vbeam + 200 V) / d |
| Spacecraft acceleration | a = F / M |
| Position integration over a constant-acceleration interval | Δr = vΔt + ½aΔt² |
| Velocity integration | Δv = aΔt |
| Propellant consumed | mprop = ṁt |

Here ηᵤ is propellant utilization, not overall electrical efficiency; ṁ is total supplied propellant flow. The model assumes singly charged ions, parallel useful exhaust and ideal voltage-to-kinetic-energy conversion.

The screen/plasma potential is approximated by +Vbeam; accelerator bias is fixed at −200 V relative to the downstream beam. Ions gain energy through the gap and lose some after the negative accelerator, so final exit speed depends on net beam voltage rather than the entire inter-grid voltage difference. The grid-gap sweep and enlarged drawing are illustrative, not validated flight-engine geometry.

For exhaust pitch p and yaw y, the spacecraft-force convention is:

- Fx = F cos(p) cos(y)
- Fy = −F cos(p) sin(y)
- Fz = −F sin(p)

Positive exhaust deflection produces force in the opposite transverse direction. These coordinates are a simulation convention; experimental sensor axes must be mapped and calibrated explicitly.

## Thruster Pointing Gimbal: planned measurement comparison

The Mission workspace includes a comparison area for bench pointing data: repeated-angle holds, response timing and independent yaw-angle measurements. No experimental results are preloaded. Real measurements must be collected and imported before claiming agreement with hardware.

The physical two-axis gimbal is a design-stage project. It has not been built or tested. A later restrained fan experiment would demonstrate redirected force in air; it would not measure ion thrust or validate spaceflight trajectories.

## Scope and limitations

- Constant spacecraft mass; no gravity, atmospheric drag or orbital dynamics.
- Constant force during each integration interval; full-burn comparisons assume settings remain constant for the complete burn.
- No plasma-transport, ion-optics focusing, power-supply, grid-current limit, erosion or thermal solution.
- No calculated total electrical input power or overall electrical efficiency.
- Magnetic confinement and collisions are qualitative visualizations; magnetic field strength does not change calculated thrust.
- Particles, animation times, grid spacing in the drawing and spacecraft dimensions are visually scaled.
- Torque estimates use hypothetical geometry; they do not integrate body rotation.
- Simulation values are predictions, not measured engine performance.

This is an educational and portfolio simulator, not an engineering-validated propulsion, orbital or powered-landing design tool.

## Development and attribution

This project began in a physics course and has been extended into an independent aerospace portfolio project. Caleb Watkins directs its goals and iterations. AI tools, including ChatGPT/Codex and Claude, assisted with implementation, corrections and visualization. Hardware measurements, bench experiments and their results must be credited separately from generated code or calculated outputs.

## Run locally

Download `index.html` and open it in a modern browser. The simulator is a self-contained HTML/CSS/JavaScript application with Canvas graphics. It needs no backend, external script library or build process.

The optional `test-workspaces.cjs` regression harness requires Node.js and `@napi-rs/canvas`; these are development dependencies, not requirements for using the website. Run it with `node test-workspaces.cjs`. Generated test images are temporary outputs and are not hardware measurements.

## References

- [NASA: Ion Propulsion fact sheet](https://www.nasa.gov/wp-content/uploads/2015/08/ionpropfact_sheet_ps-01628.pdf)
- [JPL, Goebel and Katz: Ion Thruster Accelerator Grids](https://descanso.jpl.nasa.gov/SciTechBook/series1/Goebel_05_Chap5_Grids.pdf)
- [NASA Dawn: Navigating with ion propulsion](https://science.nasa.gov/mission/dawn/technology/navigating/)
- [Three Point Charges — Electric Field](https://alo.academy/html5/MOM/MOM-E-Three-point-charges-EField.htm)
- [One Charge in a Magnetic Field](https://alo.academy/html5/magnetism/One-charge-in-B.htm)
- [Spacecraft](https://alo.academy/html5/MOM/MOM-spacecraft.htm)
