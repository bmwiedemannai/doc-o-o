---
layout: main
title: Draw and edit pictures with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Draw and edit pictures with openSUSE

| Application | Good for | Package |
|---|---|---|
| Inkscape | Logos, posters and other drawings that stay sharp at any size | `inkscape` |
| Krita | Painting and comics, also with a graphics tablet | `krita` |
| GIMP | Editing photos and other images | `gimp` |
| darktable | Developing raw photos from a camera | `darktable` |
| digiKam | Sorting a large photo collection | `digikam` |
| Hugin | Joining photos to a panorama | `hugin` |
| Blender | 3D pictures and animation | `blender` |
| ImageMagick | Changing many images with one command | `ImageMagick` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

## Try it: design a poster

Install Inkscape:

```bash
sudo zypper install inkscape
```

Inkscape saves drawings as SVG, a text format that you can also write yourself. Save this as `poster.svg`:

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="1280" height="720">
  <rect width="1280" height="720" fill="#173f4f"/>
  <circle cx="640" cy="290" r="170" fill="#73ba25"/>
  <path d="M600 210 L600 370 L730 290 Z" fill="white"/>
  <text x="640" y="600" font-size="90" font-family="sans-serif"
        text-anchor="middle" fill="white">Ode to Joy</text>
</svg>
```

Open the file in Inkscape. Move the shapes, change the colors and write your own text. Then save it and turn it into a picture for the web:

```bash
inkscape poster.svg --export-filename=poster.png
```

Because the drawing consists of shapes and not of pixels, you can also make a large version for printing:

```bash
inkscape poster.svg --export-width=5120 --export-filename=poster-large.png
```

## Try it: shrink a folder of photos

Install ImageMagick with `sudo zypper install ImageMagick`. Open a terminal in a folder with JPEG photos. These commands make copies that fit into 1600 × 1600 pixels and put them in a new folder called `small`. Your originals stay as they are:

```bash
mkdir small
magick mogrify -path small -resize '1600x1600>' *.jpg
```

If the names of your photos end in `.JPG`, write `*.JPG` instead.

To learn more, see the [Inkscape tutorials](https://inkscape.org/learn/tutorials/), the [Krita manual](https://docs.krita.org/) and the [GIMP tutorials](https://www.gimp.org/tutorials/).

</div>
