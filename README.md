# Ion Explorers — Ion Thruster Mission Simulator

**PHYS 2211 | AI-assisted educational simulation | Aerospace propulsion**

[Launch the interactive simulator](https://ion-thruster-mission-simulator.c3gc.chatgpt.site/)

Ion Explorers is a browser-based simulation of a gridded ion thruster. My project partner and I developed it for a physics course to explore how electricity, magnetism, and momentum can propel a spacecraft. We wanted someone with little physics or chemistry background to be able to follow the process, experiment with the controls, and understand why the results change.

![Ion Explorers thruster animation, live controls, and equation guide](screenshots/01-thruster-and-controls.jpg)

## How it works

1. **Feed propellant:** Neutral xenon enters the ionization chamber.
2. **Confine electrons and ionize:** Magnetic forces bend already-moving electrons into curved paths, increasing their opportunities to collide with xenon. An energetic collision can remove an electron from a neutral atom: **e⁻ + Xe → Xe⁺ + 2e⁻**.
3. **Accelerate ions:** An electric field between two charged grids accelerates the positively charged ions.
4. **Produce thrust:** Ions leave as a high-speed exhaust beam. Conservation of momentum produces spacecraft thrust in the opposite direction.
5. **Neutralize the plume:** An external neutralizer supplies electrons to the outgoing ion beam, reducing charge buildup on the spacecraft and in the exhaust.

![Step-by-step electron-impact ionization and magnetic confinement lesson](screenshots/02-ionization-and-magnetic-field.jpg)

## Interactive controls

| Control | What it changes in the model |
| --- | --- |
| Propellant species | Ion mass: xenon, krypton, or argon |
| Accelerating voltage | Electric field, ideal exit speed, and thrust |
| Grid spacing | Visible grid separation and electric field; ideal exit speed stays constant at fixed voltage |
| Mass flow rate | Amount of propellant entering per second and modeled thrust |
| Useful beam fraction | Fraction of propellant contributing to the modeled useful exhaust beam |
| Magnetic field | Electron path curvature and qualitative collision opportunities |
| Spacecraft mass | Acceleration produced by a given thrust |
| Burn duration | Estimated velocity gain, propellant consumption, and distance added |

## Physics model

The calculations connect the physics of individual charged particles to a simplified spacecraft mission.

| Quantity | Relationship |
| --- | --- |
| Magnetic force (perpendicular motion) | Fᵦ = \|q\|vB |
| Electron gyroradius (perpendicular motion) | r = mₑv/(\|qₑ\|B) |
| Electric field between grids | E = ΔV/d |
| Ideal ion exit speed | vₑ = √(2qΔV/mᵢ) |
| Estimated thrust | F = ηṁvₑ |
| Spacecraft acceleration | a = F/M |
| Specific impulse | Isp = vₑ/g₀ |
| Velocity gained during a burn | Δv ≈ at |
| Propellant consumed | m = ṁt |
| Added distance from constant acceleration | Δx = ½at² |

Here, η is the useful-beam fraction, ṁ is the total propellant mass flow, and M is the assumed constant spacecraft mass. The model uses singly charged ions and a representative 25 eV electron to calculate the gyroradius.

### Example simulation run

Using xenon, 2,500 V accelerating voltage, an 18 mm grid gap, 4 mg/s mass flow, an 80% useful beam fraction, a 0.020 T magnetic field, 500 kg spacecraft mass, and a 30-day burn, the simulator reports:

- Electric field: 138.89 kV/m
- Ideal ion exit speed: 60.6 km/s
- Estimated thrust: 193.97 mN
- Estimated spacecraft velocity gain: 1.01 km/s

These are calculated teaching-model outputs, not measurements from an actual thruster.

![Calculated performance indicators and 30-day velocity gain graph](screenshots/03-mission-performance.jpg)

![Mission view showing forward rocket motion opposite the exhaust direction](screenshots/04-spacecraft-mission.jpg)

## Development process and feedback

This was an AI-facilitated team project. We used ChatGPT and Codex to help develop the HTML, CSS, and JavaScript, and guided the iterations through prompts, classroom feedback, and testing.

Our professor's feedback helped us make the physics clearer. We separated the ionization chamber from the accelerating grids, improved the visualization of electron paths and ion acceleration, added an electron-impact collision sequence, and moved numerical readouts closer to the action. We also revised the controls so that changes had clearer visual or numerical consequences and added plain-language explanations of ionization, the magnetic field, and neutralization. The project culminated in a classroom presentation.

My biggest takeaway was learning to distinguish magnetic confinement (changing electron direction) from electric acceleration (increasing ion kinetic energy), and connecting both to spacecraft propulsion. This project is part of my preparation for studying aerospace engineering.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Choose **Run**, change a setting, and compare the animation and results. Switch to **Mission** to see spacecraft motion.

The simulator uses plain HTML, CSS, JavaScript, and Canvas. It is self-contained and does not require a backend, a package manager, or a build process.

## Scope and limitations

This is an educational visualization, not an engineering-validated propulsion or orbital dynamics simulator. It assumes ideal electrostatic acceleration, a uniform grid field, constant thrust and spacecraft mass, and simplified beam utilization. Particle paths and collision frequency are illustrative rather than a time-accurate plasma model; magnetic field strength does not directly change the numerical thrust calculation. It does not calculate full plasma behavior, power requirements, grid erosion, or real orbital trajectories.

## References and acknowledgments

- [Three Point Charges — Electric Field](https://alo.academy/html5/MOM/MOM-E-Three-point-charges-EField.htm)
- [One Charge in a Magnetic Field](https://alo.academy/html5/magnetism/One-charge-in-B.htm)
- [Spacecraft](https://alo.academy/html5/MOM/MOM-spacecraft.htm)
- [NASA — Dawn ion propulsion](https://science.nasa.gov/mission/dawn/technology/ion-propulsion/)
- Goebel, D. M., & Katz, I. (2008). *Fundamentals of Electric Propulsion: Ion and Hall Thrusters*. Jet Propulsion Laboratory.

Created as a PHYS 2211 team project with AI-assisted development and professor-guided revisions.
