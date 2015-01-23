__URXVT__, or __RXVT-Unicode__, is a terminal emulator that supports 256 colors, is lightweight, and is manipulated by editing the `~/.Xresources` or `~/.Xdefaults` files.  Generally, tinkering with the `~/.Xdefaults` file works out OK before you finally set your permanent settings in the `~/.Xresources` after they are loaded with `xrdb`. 

Most of URXVT's problems can be resolved by manipulating those two files.  However there are a few more important things to set if you need some guidance.

My [Lunarize](https://github.com/jrcharney/lunarize) project has a good example of what the Xresource file should look like.

## How to fix things in URXVT

### The Home and End keys capitalize things instead of jump to the beginning and end of lines.

At first I though it was a [Vim](Vim) problem, but it was actually a URXVT problem.
Add these two lines to get them working again.

```
URxvt*keysym.Home: \033[1~
URxvt*keysym.End:  \033[4~
```

### Stop making it blink when you hit something!
In `~/.Xdefaults` set `URxvt*visualBell` to `false`.

```
URxvt*visualBell: false
```

### I can't see the contents of the URXVT window when I unfocus it!  Why isn't shading doing anything?

The `URxvt*shading` setting is for _transparency_. The `URxvt*fading` setting is for _unfocused widows_.

You will want to set the fading setting real low (say 20 or less) so that when you move away from that window, it dims instead of blacks out.

```
URxvt*shading: 20
```

I've provided a who lot of explaination inside my Xresources file in the Lunarize project.

TODO: Answer more questions later.

## See also
* [Xresources](Xresources)
* [Bash](Bash)
* [Pasadena](Pasadena)
* [Lunarize](Lunarize)

## External Links
* http://crunchbang.org/forums/viewtopic.php?id=9935
* http://www.askapache.com/linux/rxvt-xresources.html
* https://code.google.com/p/joeldotfiles/source/browse/trunk/256colors2.pl - A perl script for testing out 256 colors.
* http://manpages.ubuntu.com/manpages/hardy/man1/rxvt.1.html
* http://ctkarch.org/documentation/tutorials/tuto.php?page=urxvt-transpa.xml
* https://talpadk.wordpress.com/2014/03/22/a-fast-and-beautiful-terminal/
* https://wiki.archlinux.org/index.php/rxvt-unicode
* https://wiki.archlinux.org/index.php/Home_and_End_keys_not_working
* https://wiki.archlinux.org/index.php/Xterm - A lot of Xterm features are used in RXVT and URXVT
* http://lukas.zapletalovi.com/2013/07/hidden-gems-of-xterm.html
* https://engineering.purdue.edu/ECN/Support/KB/Docs/UsingTheXdefaultsFil
* https://wiki.archlinux.org/index.php/X_resources