__Pasadena__ is a lightweight standalone compositor for [X11] desktops especially [Fluxbox].  It is a fork of the Compton compositor which corrects a lot of what was wrong with `xcompmgr` which had memory leaks.

The major differences between Pasadena and Compton is that help files are written as `man` pages rather than [Doxygen or ASCIIDoc](Never use Doxygen or ASCIIDoc for Man stuff).  Also, some changes to some of the Shell Scripts from using regular Shell (`#!/bin/sh`) to [Bash](Bash) (`#!/bin/bash`).  Also, downgrading some of the [Python] 3 requirements down to just using Python 2.

Pasadena will be a[Kodos](Kodos) feature because [Raspberry Pi](Raspberry Pi) doesn't have [OpenGL](OpenGL) support.

## External Links
* [Pasadena on Github](https://github.com/jrcharney/pasadena)
* [Compton on Github](https://github.com/chjj/compton)