# The [xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) package

## Overview

[xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) is a package built on top of the `xcolor` package that simply defines the 16 colors from Ethan Schoonover's popular [Solarized](http://ethanschoonover.com/solarized) color palette, for use in documents typeset with LaTeX & friends.

## Screenshot

Here is an example of [xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) at work in a listing typeset with the [tcolorbox](https://www.ctan.org/pkg/tcolorbox) package.

![alt tag](http://i.stack.imgur.com/m01yQ.png)

## User's guide

A complete [xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) documentation is available on [CTAN](http://www.ctan.org/pkg/xcolor-solarized). This wiki only shows the bare essentials.

### Installing the package

[xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) has been released on [CTAN](http://www.ctan.org/pkg/xcolor-solarized) and should soon become available in both MiKTeX and TeX Live (2014); you should then be able to install it directly through your package manager. Alternatively, if, for some reason, you want to install the package manually, you must download the [`xcolor-solarized.sty`](https://github.com/Jubobs/xcolor-solarized/blob/master/xcolor-solarized.sty) file and put it on a path that `pdflatex` (and friends) can see; the quickest (though not optimal) way to ensure that is to put `xcolor-solarized.sty` in the same folder as the `tex` file you're working on.

### Loading the package

Simply write `\usepackage{xcolor-solarized}` somewhere in your preamble, preferably *after* loading the [kvoptions](http://www.ctan.org/pkg/kvoptions) and [xcolor](http://www.ctan.org/pkg/xcolor) packages, if you load the latter explicitly in your document. [xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) currently offers only one (key-value) option called `prefix`.

### Using the [Solarized](http://ethanschoonover.com/solarized) colors in your documents

Loading the package will, by default, define the sixteen [Solarized](http://ethanschoonover.com/solarized) colors as `solarized-<color-name>`. For instance, the [Solarized](http://ethanschoonover.com/solarized) color known as "base02" will be available as `solarized-base02`. See further down for an example of how those colors may be used in a LaTeX document.

## An example

The code below, compiled with `pdflatex`, will produce the typeset listing shown above.

```latex
\documentclass{article}

\usepackage[T1]{fontenc}
\usepackage{beramono}
\usepackage{xcolor-solarized}
\usepackage[many,listings]{tcolorbox}

\tcbset{
  listing only,
  colback = solarized-base02,
  listing options = {style=solarizedC},
}

\lstdefinestyle{solarizedC}{
  language         = C,
  showstringspaces = false,
  keywords         = [1]{if,else,return},
  keywords         = [2]{int,char},
  keywordstyle     = [1]\color{solarized-green},
  keywordstyle     = [2]\color{solarized-yellow},
  basicstyle       = \scriptsize\ttfamily\color{solarized-base0},
  stringstyle      = \color{solarized-cyan},
  moredelim        = *[l][\color{solarized-orange}]{\#},
  moredelim        = **[s][\color{solarized-cyan}]{<}{>},
  commentstyle     = \itshape\color{solarized-base01},
  literate         = {{\%d}}{{\textcolor{solarized-red}{\%d}}}2
                     {{\%2d}}{{\textcolor{solarized-red}{\%2d}}}3
                     {{\\n}}{{\textcolor{solarized-red}{\textbackslash{}n}}}2,
}

\begin{document}
\begin{tcblisting}{}
#define UNICODE
#include <windows.h>

int main(int argc, char **argv) {
  int speed = 0, speed1 = 0, speed2 = 0; // 1-20
  printf("Set Mouse Speed by Maverick\n");
  
  SystemParametersInfo(SPI_GETMOUSESPEED, 0, &speed, 0);
  printf("Current speed: %2d\n", speed);
  
  if (argc == 1) return 0;
  if (argc >= 2) sscanf(argv[1], "%d", &speed1);
  if (argc >= 3) sscanf(argv[2], "%d", &speed2);
  
  if (argc == 2) // set speed to first value
    speed = speed1;
  else if (speed == speed1 || speed == speed2) // alternate
    speed = speed1 + speed2 - speed;
  else
    speed = speed1; // start with first value
    
  SystemParametersInfo(SPI_GETMOUSESPEED, 0,  speed, 0);
  SystemParametersInfo(SPI_GETMOUSESPEED, 0, &speed, 0);
  printf("New Speed:     %2d\n", speed);
  return 0;
}
\end{tcblisting}
\end{document}
```

## Bug Reports and Missing Features

If you find a bug or if you would like to see a feature implemented in [xcolor-solarized](https://github.com/Jubobs/xcolor-solarized), please add an entry to the [issue tracker](https://github.com/Jubobs/xcolor-solarized/issues).

## Support

For support other than bug reports and feature requests, please use the excellent Q&A site [TeX StackExchange](http://tex.stackexchange.com), of which I am a member going by the name [*Jubobs*](http://tex.stackexchange.com/users/21891/jubobs). The site is frequented by great "TeXnicians" who should be able to answer your questions about [xcolor-solarized](https://github.com/Jubobs/xcolor-solarized) in case I'm temporarily unavailable.

----

19 February 2015,
Julien Cretel