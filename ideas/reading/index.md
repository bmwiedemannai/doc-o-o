---
layout: main
title: Read books and documents with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Read books and documents with openSUSE

| Application | Good for | Package |
|---|---|---|
| Foliate | Reading e-books in GNOME | `foliate` |
| Arianna | Reading e-books in KDE Plasma | `arianna` |
| Calibre | Managing e-books and copying them to an e-reader | `calibre` |
| Okular | PDF files and other documents, with notes and highlights | `okular` |
| Papers | PDF files in GNOME | `papers` |
| MComix | Comics | `mcomix` |
| Akregator | News from many websites in one place (RSS) | `akregator` |
| Kiwix | Reading Wikipedia without an internet connection | `kiwix-desktop`, on Leap from [Flathub](https://flathub.org/apps/org.kiwix.desktop) |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

## Try it: read a classic

[Project Gutenberg](https://www.gutenberg.org/) and [Standard Ebooks](https://standardebooks.org/) offer thousands of free books whose copyright has expired in the United States. Check the rules for your country.

1. Download a book in the EPUB format, for example [Alice's Adventures in Wonderland](https://www.gutenberg.org/ebooks/11).
2. Open it in Foliate or Arianna.

If your e-reader needs another format, Calibre can convert the book. Use the name of your file instead of `alice.epub`:

```bash
sudo zypper install calibre
ebook-convert alice.epub alice.azw3
```

This does not work for books with copy protection. The [Calibre manual](https://manual.calibre-ebook.com/) explains how to copy books to your e-reader.

</div>
