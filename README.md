# Robotic Arm

Open-source robotic arm design. The repository currently contains the 3D CAD model of a single **finger assembly**, split into printable parts. This finger is just a demo starting point for physical simulation — the full arm assembly will be added as work progresses.

## Repository Structure

| File | Description |
| --- | --- |
| `finger_part.FCStd` | Master FreeCAD document containing all five finger components |
| `finger_mount.stl` | Base mount that attaches the finger to the arm/palm (~15 × 15 × 8 mm) |
| `finger_base.stl` | Base segment housing the lower joint (~15 × 15 × 18 mm) |
| `finger_proximal.stl` | Proximal (first) phalanx (~15 × 14 × 38 mm) |
| `finger_middle.stl` | Middle phalanx (~14 × 13 × 38 mm) |
| `finger_distal.stl` | Distal (fingertip) phalanx (~13 × 11 × 34 mm) |

Approximate part sizes are in millimetres. Assembled, the finger spans roughly 105 mm along its Z axis.

## Current Status

- [x] Repository initialised
- [x] Finger assembly modelled in FreeCAD (`finger_part.FCStd`)
- [x] STL meshes exported for every finger component
- [ ] Full robotic arm assembly
- [ ] Print settings / assembly guide

## Tools

- **CAD:** [FreeCAD](https://www.freecad.org/) — open `finger_part.FCStd` to view or edit the parts.
- **Slicing/Printing:** Any slicer (e.g. Cura, PrusaSlicer, OrcaSlicer) can import the `.stl` files.

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for changes, new parts, or documentation improvements.

## Collaboration

Looking for collaborators, but only one can join for now. If you want to join, please contact the existing collaborators.

## Credits

- Finger model: Arunab Pathak
- Repository setup: awahid-dev
