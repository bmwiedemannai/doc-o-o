---
layout: main
title: What you can do with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

# What you can do with openSUSE

{: .lead}
Listen to music, chat with friends, design a poster, cut a video: thousands of free applications are ready to install. Pick a topic. Each page lists good applications and has something to try. If you are new to openSUSE, read [Before you start](#before-you-start) first.

Last checked in December 2026 on Leap 16.1 and Tumbleweed: the packages can be installed, and the commands in the projects work. Not tested: working in the application windows, the Flathub versions, and 3D printing.

## Enjoy

### [Listen to music]({{ '/ideas/listening/' | prefix_locale }})

Play your collection, listen to radio stations and follow podcasts.

### [Watch videos]({{ '/ideas/watching/' | prefix_locale }})

Play films and use streaming services.

### [Read books and documents]({{ '/ideas/reading/' | prefix_locale }})

Read free classics, comics and PDF files.

### [Play games]({{ '/ideas/playing/' | prefix_locale }})

Strategy, racing, puzzles and old adventures.

## Keep in touch and organized

### [Talk to people]({{ '/ideas/chatting/' | prefix_locale }})

Chat with NeoChat, Pidgin or Signal, and meet the openSUSE community.

### [Email and calendars]({{ '/ideas/mail/' | prefix_locale }})

Set up Thunderbird, Evolution or KMail, and invite your friends to a concert.

### [Organize your life]({{ '/ideas/organizing/' | prefix_locale }})

Passwords, money, notes, your family tree and backups.

### [Learn and explore]({{ '/ideas/learning/' | prefix_locale }})

The night sky, maps, languages, and learning games for children.

## Create

### [Make music]({{ '/ideas/music/' | prefix_locale }})

Write sheet music with LilyPond or MuseScore, then record and edit sound with Audacity or Ardour.

### [Draw and edit pictures]({{ '/ideas/graphics/' | prefix_locale }})

Design with Inkscape, paint with Krita, edit photos with GIMP and darktable.

### [Create videos]({{ '/ideas/video/' | prefix_locale }})

Cut films with Kdenlive, record your screen with OBS Studio, animate in 3D with Blender.

### [Write and publish]({{ '/ideas/writing/' | prefix_locale }})

Write letters with LibreOffice, lay out a magazine with Scribus, turn plain text into a PDF or an e-book.

### [Write programs]({{ '/ideas/programming/' | prefix_locale }})

Draw a chart with a few lines of Python, build a game, try other systems in containers.

### [Design objects and electronics]({{ '/ideas/making/' | prefix_locale }})

Model parts for a 3D printer and design circuit boards.

## Before you start

### Install applications

Use the name from the "Package" column, for example:

```bash
sudo zypper install inkscape
```

You can also search for the application in Discover (KDE Plasma) or Software (GNOME). Some applications are not in the openSUSE repositories, are outdated there, or are only in those of Tumbleweed. The pages then link to [Flathub](https://flathub.org/), which you need to [set up once]({{ '/first-steps/' | prefix_locale }}#install-applications).

On Slowroll, follow the instructions for Tumbleweed.

### Follow the projects

Most projects use a terminal and small text files:

1. Create a folder for the project, for example `project` in your home folder.
2. Write the text files with a text editor such as Kate or GNOME Text Editor, not with LibreOffice. Save them in that folder, with exactly the name given on the page. Put your own pictures and other files there too.
3. Open a terminal and go to the folder. All commands of the project then find your files:

   ```bash
   cd ~/project
   ```

Some projects use files from another one. This works if you keep them all in the same folder.

Do you have another idea, or is something out of date? Please [tell us](https://github.com/openSUSE/doc-o-o/issues/new) or [suggest a change](https://github.com/openSUSE/doc-o-o/tree/main/ideas).

</div>
