---
layout: main
title: Write and publish with openSUSE
---
<div class="container py-5 ideas" lang="en" markdown="1">

[All ideas]({{ '/ideas/' | prefix_locale }})

# Write and publish with openSUSE

| Application | Good for | Package |
|---|---|---|
| LibreOffice | Letters, spreadsheets and presentations | `libreoffice` |
| Scribus | Laying out flyers and magazines | `scribus` |
| Calibre | Managing and converting e-books | `calibre` |
| LyX | Long and scientific texts, without writing LaTeX yourself | `lyx` |
| Typst | Well-designed PDF files from plain text | `typst` |
| Pandoc | Converting between document formats | `pandoc-cli` |
{: .table}

New here? See [how to install applications and follow the projects]({{ '/ideas/' | prefix_locale }}#before-you-start).

## Try it: one text, three formats

Install Pandoc:

```bash
sudo zypper install pandoc-cli
```

Save this text as `story.md`:

```markdown
---
title: The Chameleon's Journey
author: Your Name
lang: en
---

# Morning

The chameleon woke up and was **green**.

# Evening

After a long day it was *blue*, and quite happy about it.
```

Then turn it into an e-book, a document for LibreOffice and a web page:

```bash
pandoc story.md -o story.epub
pandoc story.md -o story.odt
pandoc story.md --standalone -o story.html
```

## Try it: a PDF that looks good

Install Typst:

```bash
sudo zypper install typst
```

Save this as `invitation.typ`. The last line shows how to write a formula:

```typst
#set page(paper: "a5", fill: rgb("#e8f5d8"))
#set text(size: 14pt)
#align(center)[
  = Garden Concert
  Saturday at 18:00

  #line(length: 50%)
]

We play:
- Ode to Joy
- Whatever you bring along

The area of our stage is $A = pi r^2$.
```

Then create the PDF:

```bash
typst compile invitation.typ
```

This creates `invitation.pdf`. With `typst watch invitation.typ`, the PDF is updated each time you save the text. The [Typst tutorial](https://typst.app/docs/tutorial/) shows more.

</div>
