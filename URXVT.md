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

## Xsel and Xperls

There are two things you will likely want to download to extend the functionality of URXVT:
* [xsel](http://www.vergenet.net/~conrad/software/xsel/) is a command-line program for getting and setting the contents of the X selection.  
* [urxvt-perls](https://github.com/muennich/urxvt-perls) are [Perl](Perl) extensions for URXVT

If you haven't install Perl yet, please go to that page.

```
cd ~/Software
curl -SL http://www.vergenet.net/~conrad/software/xsel/download/xsel-1.2.0.tar.gz | tar xzv
cd xsel-1.2.0/
./configure && make && sudo make install && sudo ldconfig
cd ..
```

Probably a good way to test is xsel works is to open the X11 program `xclipboard` and see if the buffer changes when you copy some text.
```
xclipboard &
```

If you type `echo $(xsel)`, that text prints on the screen!  Isn't that awesome? (I though it was when I first tried it out.  Maybe you're not easy to impress.  I hope you are.  But I'm talking to that one guy who is like "meh".) 

There is a way to paste using vim.  Take a look at [this hack](http://vim.wikia.com/wiki/Accessing_the_system_clipboard) on the Vim Wikia.

While that is going on let's get `urxvt-perls`.
```
cd ~/Software
mkdir muennich && cd muennich
git clone https://github.com/muennich/urxvt-perls.git   # Copy everything before this comment and use `xsel` with the accents! ;-)
cd urxvt-perls
mkdir -p ~/.urxvt/ext/                                  # -p allows us to make .urxvt/ then ext/ inside it
cp clipboard keyboard-select url-select ~/.urxvt/ext/   # copy those three files to the directory we made.
```

Wasn't that great! We learned a couple of good hacks along the way!

OK, next we need to edit our [.Xresource](Xresources) file.  Again, you don't really need to do anything if you grab the Xresources file from my [Lunarize](Lunarize) project.

Open with `nano` (or `vim`).
```
nano ~./Xresources
```
Add these lines. (Remember, you have to alternative of using my `~/.Xresources` file.)

Save and exit (`CTRL+O, enter, CTRL+X` or `ESC:wq`)

Update `xrdb`.
```
xrdb -merge ~/.Xresources
```
Close your terminal and reopen it.

You should be ready to rock!

## urxvt.desktop
As an added item to Lunarize, I created a `.desktop` file that would go in the '~/Desktop` folder on LXDE, GNOME, KDE, and Ubuntu Unity.  That "UXTerm" is __NOT__ `urxvt`.  So as a courtesy to you the awesome person who read this page, have that, even if you're not into using [Fluxbox](Fluxbox) like I am.

## See also
* [Xresources](Xresources)
* [Bash](Bash)
* [Perl](Perl)
* [Tmux](Tmux)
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
* http://www.vergenet.net/~conrad/software/xsel/
* https://github.com/muennich/urxvt-perls
* http://linoxide.com/linux-command/linux-cp-command/
* https://wiki.archlinux.org/index.php/Desktop_entries
* http://vim.wikia.com/wiki/Accessing_the_system_clipboard