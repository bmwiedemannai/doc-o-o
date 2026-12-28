---
layout: main
title: Listen to music with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Listen to music with openSUSE

| Application | Good for | Package |
|---|---|---|
| Elisa | A simple music player for KDE Plasma | `elisa` |
| GNOME Music | A simple music player for GNOME | `gnome-music` |
| Strawberry | Large music collections | `strawberry` |
| Rhythmbox | Music, internet radio and podcasts in one window | `rhythmbox` |
| Kasts | Podcasts, also on small screens | `kasts` |
| GNOME Podcasts | Podcasts | `gnome-podcasts` |
| Shortwave | Finding internet radio stations | [Flathub](https://flathub.org/apps/de.haeckerfelix.Shortwave) |
| MusicBrainz Picard | Correcting the titles and artists of your music files | `picard` |
| K3b | Copying audio CDs to your computer and burning CDs | `k3b` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

Copy your music to the music folder in your home folder. Most players look there first.

## Try it: internet radio

The player mpv also works without a window. This plays a station from [SomaFM](https://somafm.com/), which is paid for by its listeners:

```bash
sudo zypper install mpv
mpv https://somafm.com/groovesalad.pls
```

Press **Space** to pause, **9** and **0** to change the volume, and **q** to quit.

For free audiobooks, read by volunteers, visit [LibriVox](https://librivox.org/). To make your own music, see [Make music]({{ '/ideas/music/' | prefix_locale }}).

</div>
