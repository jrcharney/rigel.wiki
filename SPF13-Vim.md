__SPF13-Vim__ is a suite of [Vim](Vim) plugins that lets `vim` behave more like an [IDE](Interactive Development Environment).  There is another suite similiar to this call [Janus](Janus) which is used more for [Ruby](Ruby) development.

My recommendation: **DON'T INSTALL THIS!**  (╯°□°）╯︵ ┻━┻

## Pros and Cons
### Pros
* Pop up menu auto completion for new words.
* [Powerline](Powerline)
* Ideal if you are a [Python](Python) Programmer

### Cons
* Pop up menu auto completion activates on existing words, saves your spelling errors. (So haphazardous!)
* The favored use of the Solarized Theme. (Loads 500+ color schemes. Only uses one.)
* List mode is enabled by default. (Why?)
* Fancy quotes enabled when you create a new text file or edit an exiting one. (Please don't!)
* V-Line selection is a P.I.T.A. (See my [Vim](Vim) page on how to copypasta like a boss rather than a chump.)
* Using SPF13 over SSH sucks.  Thus a I changed my mind about installing it. But if you want to follow the installation instructions.

## Uninstallation Instructions
So you installed SPF13.  You tried to make using it as friendly as possible. And yet, it was as comfortable as dental surgery.

Fortunately, the SPF13 guy realized this and made an uninstallation script.  However, when you finish using it, so will your `.vimrc.local` file and the `~/.vim` directory. So **BACK UP ANYTHING THAT IS YOURS FIRST!**

```
cd ~
bash .spf13-vim-3/uninstall.sh
curl -SL https://github.com/jrcharney/lunarize/blob/master/vimrc -o .vimrc
```

Any plugins or color themes you will need to reinstall.

## What should I do instead?
Install what you want. But do it right!  (Instructions to follow, soon.)

## Installation Instructions
If you do decide to do this anyway here's what I had to say before I added the two previous sections of this article.

Using SPF13 is not recommened for new vim users, as new vim users should understand how vim works on its own first before delving into the use of power tools like SPF13.  Once you know the basics, and are comfortable doing quite a bit of stuff, then you should decide if SPF13 is right for you.

It is not necessary to install Pathogen to use SPF13 since SPF13 uses Vundle to set up Vim plugins.

1. Backup your `~/.vimrc` file.  __It WILL be deleted__ and replaced by SPF13's series of `.vimrc` files. So `cp ~/.vimrc ~/.vimrc.backup`
2. Backup your `~/.vim/` directory.  SPF13 will mercilessly wipe out anything that may be in it. So `cp -R ~/.vim ~/.vim.backup/`
3. Download and install SPF13.  The original instructions call for the use of `sh`. I find using `bash` to be more effective and with fewer problems. `curl http://j.mp/spf13-vim3 -L -o - | bash`
4. Edit `~/.vimrc.local`, this file is basically the new `~/.vimrc`.  Anything you are used to using that may be in your `~/.vimrc.backup` probably should go in `~/.vimrc.local` or in rare instances `~/.vimrc.before`.  Some of the things you may want to change are listed below especially if `~/.vimrc.local` has them set differently from what you were used to having.  Save those changes. Close `vim` and reopen it to see the new settings applied. 

## Things you can fix and how to fix them
Coming soon.  Might just rename this "SPF Serenity".

### Airline doesn't show Powerline style symbols and chevrons
See my [Airline](Airline) page on how to fix that.

### List mode is enabled, tabs are converted to spaces, hidden characters are showing, Dogs and Cats are living together! Utter chaos!

Let's fix most of the madness.  Open `~/.vimrc.local`.  If it doesn't exist, create it.  If you need help, try using another text editor like `nano`, `gedit`, or `leafpad`.

```vim
set nocompatible                        " I use this anyway. This should be the first setting set.
set shell=/bin/bash                     " Set the default shell to bash instead of sh

set background=dark                     " Use a dark background so the color scheme uses bright syntax
filetype plugin indent on               " Automatically detect file types
syntax on                               " Enable syntax highlighting
set mouse=""                            " Disable the mouse.  Great vim users use keyboard commands!
set mousehide                           " Hide the cursor while typing
scriptencoding utf-8                    " Set encoding to Unicode

colorscheme jellybeans                  " Use some other theme that ISN'T solarized. Jellybeans is good.

set tabpagemax=15             " Allow up to 15 tabs to be open in a session. Some people set this to 20.

set showmode      " Show the current mode in status line. (TODO: Is this still need if Airline is used?)
set cursorline                          " Highlight the current line

highlight Normal ctermbg=none           " Allow transparent background for normal text
highlight NonText ctermbg=none          " Ditto for nontext
highlight clear SignColumn              " Signcolumn should match the background
highlight clear LineNr     " Current line number row will have the same background color in relative mode
" highlight clear CursorLineNr  "Remove highlight color from the current line number. (Let's keep that.)
highlight CursorLine term=bold cterm=bold guibg=Grey40   " bold the current line and use a grey bkgnd

set nu                                  " show the line numbers
set noincsearch                         " Don't highlight search as you type. (Vim users use RegEx!)
set nolist                              " Don't show list characters
set wrap                                " Wrap long lines.  This can stay. Though I'd like to tweak it.
set noexpandtab                         " Don't expand tabs to spaces
```

### How do I get 256 colors?
Try changing your `$TERM` setting in `~/.bashrc` to something like `screen-256color` or `xterm-256color` or `rxvt-unicode-256color`.  (See `/usr/share/terminfo/` for a list of terminal information profiles.)

There's some other setting for Vim that you should probably add to `~/vimrc.local`, but I'll get back to that later.

TODO: Post that setting here!

### Home and End keys don't work.

If you are using [URXVT](URXVT), you may need to remap a couple of keys in the `~/.Xresources` file.

## See also
* [Vim](Vim)
* [Bash](Bash)
* [URXVT](URXVT)
* [tmux](tmux)
* [C](C programming language)
* [C++](C++)
* [Java](Java)
* [Perl](PERL)
* [PHP](PHP)
* [Python](Python)
* [Ruby](Ruby)
* [Airline](Airline)
* [Powerline](Powerline)

## External Links
* [SPF13-Vim homepage](http://vim.spf13.com/)
* [SPF13-Vim on Github](https://github.com/spf13/spf13-vim)
* [Vundle on Github](https://github.com/gmarik/Vundle.vim)