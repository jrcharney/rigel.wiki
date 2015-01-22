__SPF13-Vim__ is a suite of [Vim](Vim) plugins that

## Pros
* Pop up menu auto completion for new words.
* [Powerline](Powerline)

## Cons
* Pop up menu auto completion activates on existing words, saves your spelling errors. (So haphazardous!)
* The favored use of the Solarized Theme. (Loads 500+ color schemes. Only uses one.)
* List mode is enabled by default. (Why?)
* Fancy quotes enabled when you create a new text file or edit an exiting one. (Please don't!)
* V-Line selection is a P.I.T.A. (See my [Vim](Vim) page on how to copypasta like a boss rather than a chump.)

## Things you can fix and how to fix them
Coming soon.  Might just rename this "SPF Serenity".

### Airline doesn't show Powerline style symbols and chevrons
See my [Airline](Airline) page on how to fix that.

### List mode is enabled, tabs are converted to spaces, hidden characteers are showing, Dogs and Cats are living together! Utter chaos!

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

## How do I get 256 colors?
That's more of a [Bash](Bash) question.  It's still relevant to Vim though.

## Home and End keys don't work.

I'll have to get back to you on that.  This might be a Bash issue too if you changed your terminal.  I'm looking into it.

## See also
* [Vim](Vim)
* [Bash](Bash)
* [C](C programming language)
* [C++](C++)
* [Java](Java)
* [Perl](PERL)
* [PHP](PHP)
* [Python](Python)
* [Ruby](Ruby)
* [Airline](Airline)

## External Links
* [SPF13-Vim on Github](https://github.com/spf13/spf13-vim)