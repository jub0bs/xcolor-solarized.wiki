This wiki is under construction. (Duh!)

## What is `xcolor-solarized`?

`xcolor-solarized` is a LaTeX2e package built on top of the `xcolor` package that simply defines the 16 colors from Ethan Schoonover's popular [Solarized](http://ethanschoonover.com/solarized) color palette, for use in documents typeset with LaTeX & friends.

![alt tag](http://i.stack.imgur.com/m01yQ.png)

## Dependencies

To use `xcolor-solarized`, you need

 - a LaTeX distribution,
 - the `xcolor` package.

## How to you use `xcolor-solarized`

Simply load the package somewhere in your preamble:

```latex
\usepackage{xcolor-solarized}
```

This will define the 16 Solarized colors as `solarized-<color-name>`. For instance, the [Solarized](http://ethanschoonover.com/solarized) color known as "base02" will be available as `solarized-base02`. See further down for an example of how those colors may be used in a LaTeX document.

## Why is `xcolor-solarized` not available on CTAN and in TeX distributions?

I plan to release the package on [CTAN](http://www.ctan.org) in the near future. It should then find its way into popular TeX distributions, such as TeX Live and MiKTeK, soon after.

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