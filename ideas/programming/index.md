---
layout: main
title: Write programs on openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Write programs on openSUSE

| Application | Good for | Package |
|---|---|---|
| Kate | Editing text and code | `kate` |
| Geany | A small development environment | `geany` |
| Thonny | Learning Python | `thonny`, on Leap from [Flathub](https://flathub.org/apps/org.thonny.Thonny) |
| Godot | Making 2D and 3D games | `godot`, on Leap from [Flathub](https://flathub.org/apps/org.godotengine.Godot) |
| Git | Keeping track of changes | `git` |
| Podman | Running software in containers | `podman` |
| Distrobox | Using other Linux distributions inside yours | `distrobox` |
| Virtual Machine Manager | Running other operating systems in a window | `virt-manager` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

Compilers and interpreters are packages too, for example `gcc`, `rustup` and `nodejs-default`.

## Try it: draw a chart with Python

Install the drawing library:

```bash
sudo zypper install python3-matplotlib
```

Save this as `daylight.py`. It calculates roughly how long the days are where you live:

```python
import math
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

latitude = 49.5  # change this to your own (north: 0 to 65, south: 0 to -65)

days = range(1, 366)
hours = []
for day in days:
    tilt = -23.44 * math.cos(2 * math.pi * (day + 10) / 365)
    x = -math.tan(math.radians(latitude)) * math.tan(math.radians(tilt))
    hours.append(24 / math.pi * math.acos(x))

plt.plot(days, hours, color="#73ba25")
plt.xlabel("Day of the year")
plt.ylabel("Hours of daylight")
plt.savefig("daylight.png")
```

Then run it:

```bash
python3 daylight.py
```

Open `daylight.png` to see the chart. The [Python tutorial](https://docs.python.org/3/tutorial/) is a good place to learn the language.

## Try it: a system to experiment with

A container is a small separate system. You can install and break things inside, and your own system stays as it is:

```bash
sudo zypper install podman
podman run --rm -it registry.opensuse.org/opensuse/tumbleweed
```

You are now `root` inside a Tumbleweed container, also if you use Leap. Try `zypper install cowsay` and `cowsay hello`. Type `exit` to leave. The container and everything in it are then deleted.

</div>
