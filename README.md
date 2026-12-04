# Robotic Arm

A SolidWorks CAD project containing 3D models and assembly files for a robotic arm mechanism.

## Project Structure

- `Assembly.SLDASM`: Top-level SolidWorks assembly file connecting all components.
- `Base.SLDPRT`: The foundation/base part of the robotic arm.
- `Link1.SLDPRT` & `link2.SLDPRT`: Structural arm links.
- `Linkmotor.SLDPRT`: Motor-related structural components.
- `Arm_hand.SLDPRT`: End effector / hand mechanism part.
- `connector.SLDPRT`: Joint/connection hardware part.
- `motorrod.SLDPRT`: Actuation rod component.

## Tech Stack

- **CAD Software:** SolidWorks (`.SLDPRT`, `.SLDASM`)

## Notes

- Temporary SolidWorks lock files (starting with `~$`) and generated or large build artifacts are ignored via `.gitignore`.
