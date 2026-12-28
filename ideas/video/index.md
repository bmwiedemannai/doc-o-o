---
layout: main
title: Create videos with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Create videos with openSUSE

| Application | Good for | Package |
|---|---|---|
| Kdenlive | Cutting films with several video and sound tracks | `kdenlive` |
| Shotcut | Cutting films, with a simpler window | `shotcut` |
| OBS Studio | Recording your screen and streaming | `obs-studio`, on Leap from [Flathub](https://flathub.org/apps/com.obsproject.Studio) |
| Blender | 3D animation | `blender` |
| FFmpeg | Converting and cutting with commands | `ffmpeg` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

If an application cannot open your video, see how to [play videos and music]({{ '/first-steps/' | prefix_locale }}#play-videos-and-music).

## Try it: a picture with music

This project turns a picture and a sound file into a video. Use `poster.png` from [Draw and edit pictures]({{ '/ideas/graphics/' | prefix_locale }}) and `ode.wav` from [Make music]({{ '/ideas/music/' | prefix_locale }}), or your own files. Large photos take a long time, so [shrink them]({{ '/ideas/graphics/' | prefix_locale }}#try-it-shrink-a-folder-of-photos) first.

```bash
sudo zypper install ffmpeg
```

```bash
ffmpeg -loop 1 -framerate 25 -i poster.png -i ode.wav -c:v libvpx-vp9 -pix_fmt yuv420p -c:a libopus -shortest ode.webm
```

The result, `ode.webm`, uses the free formats VP9 and Opus and plays in current web browsers.

To cut a piece out of a video, give the start and the length. This takes ten seconds, starting at second five:

```bash
ffmpeg -ss 5 -i ode.webm -t 10 cut.webm
```

For anything longer, use Kdenlive: import your files, drag them to the timeline, cut and arrange them there, then render the film. The [Kdenlive manual](https://docs.kdenlive.org/) has a quick start.

</div>
