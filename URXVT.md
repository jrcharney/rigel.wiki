__URXVT__, or __RXVT-Unicode__, is a terminal emulator that supports 256 colors, is lightweight, and is manipulated by editing the `~/.Xresources` or `~/.Xdefaults` files.  Generally, tinkering with the `~/.Xdefaults` file works out OK before you finally set your permanent settings in the `~/.Xresources` after they are loaded with `xrdb`. 

Most of URXVT's problems can be resolved by manipulating those two files.  However there are a few more important things to set if you need some guidance.

My [Lunarize](https://github.com/jrcharney/lunarize) project has a good example of what the Xresource file should look like.

## How to fix things in URXVT

## Install URXVT *with* 256 colors!
URXVT does support 256 colors, but by default it will only support 88 colors.  This problem needs to be fixed at compile time. While Marc "Schmorp" Lehmann says that running 256 colors will use more memory, and [a benchmark test from 2007](http://martin.ankerl.com/2007/09/01/comprehensive-linux-terminal-performance-comparison/) has URXVT in the doghouse, those benchmarks were made using Ubuntu (SLOW!) and GNOME on a a machine with a Pentium M 1.5GHz processor.  (Intel's PM's were also kinda crappy.)

Surely, in 2015 (when this page is written), Schmorp has made some improvements, and thanks to a little help from the guys in the `##linux` chat room on FreeNode, the proper way to install URXVT, *with* 256 colors, not 88 is to install it from source, like this.

(One more thing if you haven't installed [Perl 5](Perl) before installing URXVT from source, do so.  Your computer may have Perl installed by default, but it's like the barebones version.  It won't hurt to do this.)
```
./configure --enable-256-color && make && sudo make install
```

The smallest things seem to cause the biggest problems, don't they?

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

### URXVT shows 88 colors not 256 colors. WTH?!

* Check that `~/.XResources` or `~/.Xdefaults` has `URxvt*terminalName=rxvt-unicode-256color`
* Check that `~/.bashrc` has `export TERM="rxvt-unicode-256color"`
* Check that `~/.tmux.conf` has `set -g default-terminal "rxvt-unicode-256color"`

If all of those are set and you still get two squares when you run the `256colors2.pl` script, you'll need to recompile URXVT.

```
./configure --enable-256-color && make && sudo make install
```

### OK, I did all that, everything is working, but my powerline/airline symbols are boxes.

I'm working on this issue.

If you are using PuTTY to access another computer running Powerline/Airline, you may be S.O.L.  I'll think of something, but don't hold your breathe.  Installing the Powerline fonts will help, but Windows (either using Cygwin or PuTTY) will likely need to put the fonts elsewhere.

### URXVT "unable to load base fontset"?

So you think you've finally flipped the switch well enough that you've decided to install URXVT on your desktop computer the same way you did on your Odroid, when

```
$ urxvt
urxvt: unable to load base fontset, please specify a valid one using -fn, aborting.
```

So you check your `.Xresources` file, sure enough you have your fonts set up.
```
URxvt*font:            xft:Liberation Mono for Powerline:size=10
URxvt*boldFont:        xft:Liberation Mono for Powerline:bold:size=10
URxvt*italicFont:      xft:Liberation Mono for Powerline:italic:autohint=true:size=10
URxvt*boldItalicFont:  xft:Liberation Mono for Powerline:bold:italic:autohint=true:size=10
! Decrease the letter space by one pixel
URxvt*letterSpace: -1
```

You've checked `fc-list` to see that the font is in the valid list of fonts.

Then you look at the options you have enabled on your Odroid's version of URXVT using `urxvt --help` and scrolling up using [tmux](tmux) (`^B PgUp`) to the first line that says `options:`

```
# Odroid
options: perl,xft,styles,combining,blink,iso14755,encodings=eu+vn+jp+jp-ext+kr+zh+zh-ext,fade,tr
ansparent,tint,XIM,frills,selectionscrolling,wheel,slipwheel,cursorBlink,pointerBlank,scrollbars
=plain+rxvt+NeXT+xterm
```

```
# Desktop
options: perl,styles,combining,blink,iso14755,encodings=eu+vn+jp+jp-ext+kr+zh+zh-ext,fade,XIM,frills,selectionscrolling,wheel,slipwheel,cursorBlink,pointerBlank,scrollbars=plain+rxvt+NeXT+xterm
```

Notice something missing?

A check with `pkg-config xft --libs` should return `-lXft`.  If it doesn't we may have to get something

dpkg --status

More than likely, you'll want tp recompile urxvt again this time include `--enable-xft`.  And since we've noticed transparency is also missing, `--enable-transparency` too.

```
./configure --enable-256-color --enable-xft --enable-transparency && make && sudo make install
```

TODO: I'm still working on that problem.  At least it is working on my Odroid.

### "urxvt: can't open display :0, aborting."

The X server isn't running.  Raspberry Pi users `startx`.  If you are using Cygwin or PuTTY on Windows, sorry, I'm stumped.  I've installed a bunch of other stuff and still didn't get anything.  IDK, maybe I'll find something someday to get it to work.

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

~~TODO: Some of these commands use the Meta key, which is equivalent to the Windows key.  The problem: Motorola lapdocks don't have Meta keys.  They have a FN key, but I don't know how to map that.~~
No worries. The ALT key is they META key.  Although, AltGr should still be designated for special characters.

```
! For these plugins use https://github.com/muennich/urxvt-perls for guidance, not the Arch Wiki page.
! For all three urxvt-perls plugins, let us set the perl extention directory.
URxvt.perl-lib: ~/.urxvt/ext/
! set which plugins to use.
URxvt.perl-ext: clipboard,keyboard-select,url-select

! keyboard-select
! Use keyboard shortcuts to select and copy text.
! TODO: Should I consider: M-c for keyboard select?
URxvt.keysym.M-Escape: perl:keyboard-select:activate
! Use the following line to overwrites the default Meta-s binding
! and allows to activate keyboard-select directly in backward search mode.
! I am not keen about this command.
URxvt.keysym.M-s: perl:keyboard-select:search

! url-select
! Use keyboard shortcuts to select URLs.
! This should be used as a replacement for the default matcher extension,
! it also makes URLs clickable with the middle mouse button.
! Hopefully we can use right click instead.
! As much as I detest using the mouse, when you click on URLs, it makes sense.
URxvt.keysym.M-u: perl:url-select:select_next
! Select which program to handle urls.
! Alternatively, we could use /usr/bin/firefox
URxvt.url-select.launcher: /usr/bin/xdg-open
! use a mouse button to click-open urls. The default is 2 (right click)
! TODO: can I shift+left click to do this?
URxvt.url-select.button:2
! under line any urls.
! TODO: Is there an option to do this on hover?
URxvt.url-select.underline: true
! Set the color for underline text.
! Most people just set this to yellow if on a black background.
! Blue on a white background.
URxvt.colorUL: #ffff00
! Set the color for the underline itself.  If not set, it will use the foreground color.
URxvt*underlineColor: #ffff00

! clipboard
! Use keyboard shortcuts to copy the selection to the clipboard 
! and to paste the clipboard contents (optionally escaping all special characters).
! Me gusta.
URxvt.keysym.M-c:   perl:clipboard:copy
URxvt.keysym.M-v:   perl:clipboard:paste
URxvt.keysym.M-C-v: perl:clipboard:paste_escaped
! The default copy and paste clipboard commands URXVT usrs 
! URxvt.clipboard.copycmd:  xsel -ib
! URxvt.clipboard.pastecmd: xsel -ob
```
Save and exit (`CTRL+O, enter, CTRL+X` or `ESC:wq`)

Alternatively, you can copy all that code, and then use this command in `urxvt` to append it to `~/.Xresources`.
```
echo "$(xsel)" >> ~/.Xresources
```

Update `xrdb`.
```
xrdb -merge ~/.Xresources
```
Close your terminal and reopen it.

You should be ready to rock!

Try it out, open `vim`, press `i` to go into Insert Mode and press ALT+C (or as it calls it M-C)
You've pasted that buffer.  And if you scroll up you will noticed that the URL is in a different color.

By the way, I hope to make `xsel` the official clipboard program for `tmux`.  Some folks have chosen to use `xclip`  but it's such a pain.  Remember, [K.I.S.S.](Keep It Simple Stupid]!

## Changing the font and getting the Powerline fonts.
You've made it this far, let's change the font.  Since I have big plans for [Powerline fonts](https://github.com/powerline/fonts) to be incorporated for things like Vim and Tmux, let's install those!

```
cd ~/Software
mkdir powerline && cd powerline
git clone https://github.com/powerline/fonts.git
cd fonts
./install.sh
```
This will copy the fonts you just downloaded into `~/.fonts`.

Now to set the font.  Open `~/.Xresources`. Time to use those rad new copypasta powers of yours!
When you change the font, it might be ideal to change the geometry.
```
URxvt*geometry:        96x30
URxvt*font:            xft:Inconsolata for Powerline:size=10
URxvt*boldFont:        xft:Inconsolata for Powerline:bold:size=10
URxvt*italicFont:      xft:Inconsolata for Powerline:italic:autohint=true:size=10
URxvt*boldItalicFont:  xft:Inconsolata for Powerline:bold:italic:autohint=true:size=10
```
Save and exit the text editor.

Update `xrdb`.
```
xrdb -merge ~/.Xresources
```
Close your terminal and reopen it.  It may take a few times to find the right font.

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
* https://github.com/powerline/fonts
* http://powerline.readthedocs.org/en/latest/tips-and-tricks.html