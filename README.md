# MM-Hand Mechanical Design

This repository contains the mechanical files for the MM-Hand dexterous hand, its modular motor hub, and the teleoperation mounting brackets. It includes printable parts, editable Autodesk Fusion assemblies, and separate robot descriptions for the left and right hands. For step-by-step assembly instructions, see the [MM-Hand Assembly Guide](https://github.com/mm-hand/docs/wiki/Assembly-Guide).

To download the models and their mesh files, install [Git LFS](https://git-lfs.com/) and run:

```bash
git lfs install
git clone https://github.com/mm-hand/mmhand-structure.git
cd mmhand-structure
```

## Print a part

Choose a component below. Use **3MF** to inspect the supplied print job in Bambu Studio, **STEP** to work with solid geometry, or **STL** to slice a part using your own printer profile. The finger and palm folders each contain separate left- and right-hand print jobs.

| Component | Files | Supplied print profile | Layer height |
| --- | --- | --- | --- |
| Fingers and thumb | [3MF](3d-printing/finger/3MF/) · [STEP](3d-printing/finger/STEP/) · [STL](3d-printing/finger/STL/) | Bambu Lab X2D | 0.08 mm |
| Palm | [3MF](3d-printing/palm/3MF/) · [STEP](3d-printing/palm/STEP/) · [STL](3d-printing/palm/STL/) | Bambu Lab X2D | 0.16 mm |
| Modular motor hub | [3MF](3d-printing/motorhub/3MF/) · [STEP](3d-printing/motorhub/STEP/) · [STL](3d-printing/motorhub/STL/) | Bambu Lab X2D | 0.20 mm |
| Teleoperation brackets | [3MF](3d-printing/teleoperation/3MF/) · [STEP](3d-printing/teleoperation/STEP/) · [STL](3d-printing/teleoperation/STL/) | Bambu Lab H2C | 0.20 mm |

Each `.gcode.3mf` file contains sliced G-code. All nine jobs specify PLA and a 0.4 mm nozzle. If your printer, nozzle, or material differs, slice the relevant STEP or STL with settings for your machine.

## Edit an assembly in Autodesk Fusion

| Assembly | Native file |
| --- | --- |
| MM-Hand | [Hand assembly (.f3z)](hand/mmhand_assembly.f3z) |
| Modular motor hub with metal winch | [Motor hub (.f3d)](motorhub/MotorHub%20Modular_Metal%20Winch.f3d) |
| Teleoperation mount | [Teleoperation assembly (.f3d)](teleoperation/Teleoperation%20Assembly.f3d) |

Upload the hand assembly to your Fusion project as a single `.f3z` archive to keep its linked components together. A separate [Fusion archive](mmhand_description/mmhand_assembly.f3z) is included alongside the robot descriptions. Use the December 2 assembly in `hand/` for mechanical design changes. The October 1 archive in `mmhand_description/` is retained as a reference.

## View the left or right hand model

After cloning the repository, choose the model folder for the hand you need. In a URDF viewer, open the `.urdf` file inside its `urdf/` directory. Keep the sibling `meshes/` directory in place so the viewer can resolve the relative STL paths.

| Hand | Model folder | URDF entry point |
| --- | --- | --- |
| Left | [Left-hand description](mmhand_description/left/mmhand_left_hand_assembly_description/) | [mmhand_left_hand_assembly.urdf](mmhand_description/left/mmhand_left_hand_assembly_description/urdf/mmhand_left_hand_assembly.urdf) |
| Right | [Right-hand description](mmhand_description/right/mmhand_right_hand_assembly_description/) | [mmhand_right_hand_assembly.urdf](mmhand_description/right/mmhand_right_hand_assembly_description/urdf/mmhand_right_hand_assembly.urdf) |

Each model folder also includes the skeleton origins and export diagnostics. The [Skeleton URDF Exporter](mmhand_description/Skeleton_URDF_Exporter.zip) is provided for working with the Fusion export workflow.

## License

See the [MM-Hand licensing guide](LICENSING.md) for terms covering the mechanical design files, documentation, and software.
