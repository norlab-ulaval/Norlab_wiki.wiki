Ti*k*Z is a nice LaTeX library to generate figures for articles and for presentations in a clean and professional way. A good tutorial about Ti*k*Z is available [on the wiki][tikz-tutorial].

Yet, LaTeX only compiles PDF files, which can be cumbersome when importing figures in a Powerpoint-like (Google Slides, Keynote, etc) presentation. If using `beamer` to create presentations in LaTeX is an option, it can be better in certain contexts to compile LaTeX to image files (jpg, png, etc). This tutorial shows how to setup your computer (or Overleaf) to compile Ti*k*Z figures in images.

## Initial setup on your machine (for local LaTeX compilation)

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

Here is [a minimal working example]() of a LaTeX document that would generate image files :

```tex
% !TEX program = pdflatex
% !TEX options = --shell-escape -synctex=1 -interaction=batchmode -halt-on-error -file-line-error "%DOC%"

\documentclass[preview, tikz, border=7pt, convert={density=600, png}]{standalone}

\usepackage{tikz}
\usetikzlibrary{shapes,arrows.meta,backgrounds}
\tikzset{
    white background/.style={
        show background rectangle,
        tight background,
        background rectangle/.style={
            fill=white
        }
    }
}

\begin{document}
\begin{tikzpicture}[white background]
    \node [rectangle] (a_block) {This is a block};
\end{tikzpicture}

\begin{tikzpicture}[white background]
    \node [rectangle] (another_block) {This is another block in a new page};
\end{tikzpicture}

\end{document}
```

Let's examine this example line by line :

### Compilation method

<!--

```tex
% !TEX program = pdflatex
% !TEX options = --shell-escape -synctex=1 -interaction=batchmode -halt-on-error -file-line-error "%DOC%"
```




The problem is that it allows for almost everything. A tex file is meant to be portable, and one shouldn't have to fear any security issue when compiling a third-party file. So by default, this primitive is disabled.

If an user needs to use it, he needs to explicitely tell the compiler that he trusts the author of the file with shell interaction, and that's exactly the point of the optional --shell-escape argument.


For compiling image files using LaTeX, we must use the `standalone` document class.

--shell-escape
 -->

## Retrieving the images

* If you use a local compiler, the image files are directly inside your current working directory. 
* If you use Overleaf, you can download the image files with the `Other logs and files` button at the bottom of the log pane :

<p align="center">
   <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/Tikz-pictures-standalone/overleaf-image-export.png" alt="OVerleaf Export" height="350"/>
</p>



[tikz-tutorial]: https://github.com/norlab-ulaval/Norlab_wiki/wiki/Tutorial:-Tikz
[image-magick]: https://imagemagick.org/index.php
[ghostscript]: https://www.ghostscript.com/