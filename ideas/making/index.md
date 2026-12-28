---
layout: main
title: Design objects and electronics with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Design objects and electronics with openSUSE

| Application | Good for | Package |
|---|---|---|
| FreeCAD | Technical 3D models | `FreeCAD`, on Leap from [Flathub](https://flathub.org/apps/org.freecad.FreeCAD) |
| OpenSCAD | 3D models described in a text file | `openscad`, on Leap from [Flathub](https://flathub.org/apps/org.openscad.OpenSCAD) |
| Blender | Freely shaped 3D models | `blender` |
| PrusaSlicer | Preparing models for a 3D printer | `PrusaSlicer` |
| KiCad | Circuit diagrams and circuit boards | `kicad` |
| Arduino IDE | Programming small boards | [Flathub](https://flathub.org/apps/cc.arduino.IDE2) |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

## Try it: a pen holder

On **Tumbleweed**, install OpenSCAD with:

```bash
sudo zypper install openscad
```

On **Leap**, [set up Flathub]({{ '/first-steps/' | prefix_locale }}#install-applications), then run:

```bash
flatpak install flathub org.openscad.OpenSCAD
```

Save this as `penholder.scad`. All sizes are in millimeters:

```openscad
height = 90;
radius = 35;
wall = 3;

difference() {
  cylinder(h = height, r = radius, $fn = 6);
  translate([0, 0, wall])
    cylinder(h = height, r = radius - wall, $fn = 6);
}
```

Open the file in OpenSCAD and press **F5** to see it. The program takes a six-sided block and cuts a smaller one out of it. Change `$fn = 6` to `$fn = 100` in both places to make it round.

To print it, press **F6** to calculate the final shape and **F7** to save it as an STL file. Open that file in PrusaSlicer, choose your printer and material, and slice it.

To learn more, see the [OpenSCAD documentation](https://openscad.org/documentation.html) and the [KiCad documentation](https://docs.kicad.org/).

</div>
