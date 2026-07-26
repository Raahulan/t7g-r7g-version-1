# GitHub Upload Guide

## Repository Details

**Name**

```text
t7g-r7g-version-1-kicad
```

**Description**

```text
T7G and R7G Version 1 PCB designs developed in KiCad 10 as a practical project for learning schematic capture, PCB layout, routing, and 3D visualisation.
```

## Before Uploading

This ZIP already contains all six uploaded images and complete GitHub
documentation.

Add the original KiCad project files into:

```text
Hardware/T7G/KiCad/
Hardware/R7G/KiCad/
```

## Recommended File Arrangement

```text
Hardware/T7G/KiCad/T7G_V1.kicad_pro
Hardware/T7G/KiCad/T7G_V1.kicad_sch
Hardware/T7G/KiCad/T7G_V1.kicad_pcb

Hardware/R7G/KiCad/R7G_V1.kicad_pro
Hardware/R7G/KiCad/R7G_V1.kicad_sch
Hardware/R7G/KiCad/R7G_V1.kicad_pcb
```

## GitHub Web Upload

1. Extract this ZIP.
2. Add your KiCad source files into the correct folders.
3. Create a new public repository on GitHub.
4. Use the repository name shown above.
5. Select **Add file → Upload files**.
6. Upload the contents of the extracted project folder.
7. Use this commit message:

```text
Add T7G and R7G Version 1 KiCad PCB project
```

8. Commit directly to the `main` branch.

## Important

The native KiCad project files and manufacturing outputs are not inside this
package because they were not uploaded. Placeholder notes are included in the
correct folders.
