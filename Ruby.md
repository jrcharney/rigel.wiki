__Ruby__ is a dynamic, reflective, object-oriented, general-purpose programming language. It was designed and developed by Yukihiro "Matz" Matsumoto.

## Install Ruby using RVM
The easiest way to install RVM, which is also the eaisest way to install [Ruby on Rails](Ruby on Rails) and [JRuby](JRuby), a Ruby implementation built ontop of the Java Virtual Machine.

__WARNING!__ If you are running [tmux](tmux) inside the terminal you are using, exit that first!  Some of the RVM installation stuff might not install right within it.

For this installation, we're going to go all out and install Ruby on Rails with Ruby.

```
cd ~
gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3  # Note: If this fails, try running it again.
curl -SL https://get.rvm.io | bash -s stable --rails       # Install Ruby. Adding --rails also installs RoR
source ~/.rvm/scripts/rvm                                  # Activate RVM
rvm requirements                                           # See any dependency requirements
echo `export PATH="$PATH:$HOME/.rvm/bin"' >> ~/.profile    # Add the RVM path to $PATH
```

NOTE: RVM will look for these packages in apt-get: gawk, libreadline6-dev, libssl-dev, libyaml-dev, libsqlite3-dev, sqlite3, libgdbm-dev, libncurses5-dev, bison, libffi-dev.

## Gems worth installing
* compass
* sass
* haml
* execjs
* less
* commonjs

## See Also
* [Ruby on Rails](Ruby on Rails)
* [JRuby](JRuby)
* [Python](Python)
* [Node](Node)
* [Perl](Perl)
* [Haskell](Haskell)
* [OCAML](OCAML)
* [GCC](GCC) - `gcc` and `g++`
* [Java](Java)
* [Don't Repeat Yourself](Don't Repeat Yourself)
* [Janus](Janus)

## External Links
* https://www.ruby-lang.org/
* http://rvm.io/
* http://tryruby.org/
* http://www.ruby-doc.org/
* http://rubyonrails.org/
* https://rubygems.org/
* http://jruby.org/
* https://github.com/carlhuda/janus
* https://github.com/wayneeseguin/rvm