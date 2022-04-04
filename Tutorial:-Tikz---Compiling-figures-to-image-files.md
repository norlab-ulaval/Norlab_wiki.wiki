Ti*k*Z is a nice LaTeX library to generate figures for articles and for presentations in a clean and professional way. A good tutorial about Ti*k*Z is available [on the wiki][tikz-tutorial].

Yet, LaTeX only compiles PDF files, which can be cumbersome when importing figures in a Powerpoint-like (Google Slides, Keynote, etc) presentation. If using `beamer` to create presentations in LaTeX is an option, it can be better in certain contexts to compile LaTeX to image files (jpg, png, etc). This tutorial shows how to setup your computer (or Overleaf) to compile Ti*k*Z figures in images.

## Initial setup on your machine (if compiling LaTeX locally)

When LaTeX compiles Ti*k*Z pictures into image files, it actually compiles a PDF and then it convert this PDF into a JPG or a PNG using :

* [Ghostscript][ghostscript] to handle PDF files
* [ImageMagick][image-magick] to create image files

These two softwares are generally installed by default on Ubuntu. Yet, it's a good practice to verify that we have both and the right versions : 

```sh
gs --version # gs ≥ 9.24
convert --version  # Must be ImageMagick 6+
```

GhostScript used to have a security vulnerability until GhostScript version 9.24. Since we have a version of GhostScript that is higher than 9.24, GhostScript is safe enough to disable all security policies that are added by default in its configuration.
To remove these security policies, we must edit `/etc/ImageMagick-6/policy.xml` and remove the following lines from the file:

```xml
<!-- disable ghostscript format types -->
<policy domain="coder" rights="none" pattern="PS" />
<policy domain="coder" rights="none" pattern="PS2" />
<policy domain="coder" rights="none" pattern="PS3" />
<policy domain="coder" rights="none" pattern="EPS" />
<policy domain="coder" rights="none" pattern="PDF" />
<policy domain="coder" rights="none" pattern="XPS" />
```

## Compiling a Ti*k*Z figure in LaTeX

... 

[tikz-tutorial]: https://github.com/norlab-ulaval/Norlab_wiki/wiki/Tutorial:-Tikz
[image-magick]: https://imagemagick.org/index.php
[ghostscript]: https://www.ghostscript.com/