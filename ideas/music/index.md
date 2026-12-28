---
layout: main
title: Make music with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Make music with openSUSE

| Application | Good for | Package |
|---|---|---|
| Audacity | Recording and editing sound | `audacity` |
| Ardour | Recording and mixing many tracks | `ardour` |
| MuseScore | Writing sheet music with the mouse and keyboard | `musescore` |
| LilyPond | Beautiful sheet music from a text file | `lilypond` |
| Frescobaldi | A comfortable editor for LilyPond | `frescobaldi` |
| LMMS | Making electronic music | `lmms`, on Leap from [Flathub](https://flathub.org/apps/io.lmms.LMMS) |
| Hydrogen | Programming drums | `hydrogen`, on Leap from [Flathub](https://flathub.org/apps/org.hydrogenmusic.Hydrogen) |
| Mixxx | Mixing as a DJ | `mixxx`, on Leap from [Flathub](https://flathub.org/apps/org.mixxx.Mixxx) |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

## Try it: from notes to sound

Install LilyPond for the sheet music, FluidSynth with a set of instruments for the sound, and Audacity:

```bash
sudo zypper install lilypond fluidsynth fluid-soundfont-gm audacity
```

Save this text as `ode.ly`:

```lilypond
\version "2.24.0"
\header {
  title = "Ode to Joy"
  composer = "Ludwig van Beethoven"
}
\score {
  \relative {
    \key d \major
    \tempo 4 = 120
    fis'4 fis g a | a g fis e | d d e fis | fis4. e8 e2 |
    fis4 fis g a | a g fis e | d d e fis | e4. d8 d2 \bar "|."
  }
  \layout { }
  \midi { }
}
```

The letters are the notes, and the numbers are their lengths: `4` is a quarter note, `2` a half note. Turn the file into sheet music:

```bash
lilypond ode.ly
```

You now have `ode.pdf` to print and `ode.midi` to play. Turn the second one into a sound file:

```bash
fluidsynth -ni -g 1 -F ode.wav /usr/share/sounds/sf2/FluidR3_GM.sf2 ode.midi
```

Open `ode.wav` in Audacity. Record yourself singing or playing along, add effects, and export the result.

Next, change some notes, or replace `\relative {` with `\new Staff \with { midiInstrument = "violin" } \relative {` to hear a violin. The [LilyPond learning manual](https://lilypond.org/doc/v2.24/Documentation/learning/index.html) explains chords, lyrics and several voices.

</div>
