> **THIS PAGE IS OBSOLETE!** I've moved on to the Hacktop project.  See the article for installing Ruby for Raspberry Pi 2 [here](https://github.com/jrcharney/hacktop/wiki/Ruby).

TODO: I want to ad a section about [Jekyll](http://jekyllrb.com/) later.

__Ruby__ is a dynamic, reflective, object-oriented, general-purpose programming language. It was designed and developed by Yukihiro "Matz" Matsumoto.

## Install Ruby using RVM
The easiest way to install RVM, which is also the easiest way to install [Ruby on Rails](Ruby on Rails) and [JRuby](JRuby), a Ruby implementation built ontop of the Java Virtual Machine.

__WARNING!__ If you are running [tmux](tmux) inside the terminal you are using, exit that first!  Some of the RVM installation stuff might not install right within it.

For this installation, we're going to go all out and install Ruby on Rails with Ruby (a.k.a. Rails).

```
cd ~
gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3  # 1. Note: If this fails, try running it again.
curl -SL https://get.rvm.io | bash -s stable --ruby        # 2. Install Ruby. Don't forget the "--ruby" part! If you don't include it, you'll just have RVM stuff installed but not Ruby.
echo "source ~/.profile" >> ~/.bash_profile                # 3. A new version of RVM appears to create the export paths for RVM now.
source ~/.rvm/scripts/rvm                                  # 4. Activate RVM
rvm requirements                                           # 5. See any dependency requirements. If you are installing from cygwin, look up the missing software in the cygwin setup program. Try this step until "Requirements installation successful."

# echo 'export PATH="$PATH:$HOME/.rvm/bin"' >> ~/.profile    # Add the RVM path to $PATH (Not necessary anymore since it's already done in an earlier step.)
ruby --version                                             # 6. Check what version of ruby is installed if ruby is not found, something went wrong.
```

In lieu of using the `--rails` argument in the curl command, I recommend running `gem install rails` later.  This would be recommended if you are thinking about using Jekyll instead of Ruby on Rails or if you are installing Ruby for Raspberry Pi.

For Cygwin, if a couple of the requirements for the `rvm requirements` step is to install `mingw64-i686-gcc, mingw64-x86_64-gcc`, install `mingw64-i686-gcc-core, mingw64-x86_64-gcc-core, mingw64-i686-g++, mingw64-x86_64-g++`, but none of the packages for Ada, Fortran, or ObjC.  Those files are corrupt apparently.

NOTE: RVM will look for these packages in apt-get: gawk, libreadline6-dev, libssl-dev, libyaml-dev, libsqlite3-dev, sqlite3, libgdbm-dev, libncurses5-dev, bison, libffi-dev.

TODO: Show how to write a ruby script end execute it.

TODO: Wasn't there some program that could make ruby programs into executable programs?

## IRB
Much like Python, Ruby has an interactive shell called `irb`.

## Rails projects
Since I chose to install Rails with Ruby, I can start a new rails project by running the following command.
```
rails new $project_dir
```

Rails projects use the Model-View-Controler (MVC) software architectual pattern.  My knowledge on Rails in quite limited at the moment.

TODO: Show how to create a rails project

## Install JRuby and set which Ruby as default

PREQUIREMENT: If you haven't installed [Java](Java) do so.  From Oracle would be better than whatever IcedTea stuff that came with Odroid. The Java page has instructions for that.

We have Ruby and Rails installed, now it's time to install one more piece of the puzzle: [JRuby](JRuby).  But when we do it, we will also need to know how to set our default version of ruby.

```
rvm install jruby             # Download and install jruby
rvm list                      # take note that ruby is not the current shell that irb is using.
rvm use ruby-2.2.0 --default  # set ruby as the irb shell.  As a good measure, let's remind it to set it as the default shell.
```

We can always set JRuby as the IRB shell by using `rvm use jruby` when we need it.

Before we wrap this up, close the terminal then reopen it.  Check our versions of RVM and Ruby.
```
rvm --version
rvm 1.26.9 (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]
ruby --version
ruby 2.2.0p0 (2014-12-25 revision 49005) [armv7l-linux-eabihf]
```
Great!  Now let's see how the path look.

```
echo $PATH
/usr/lib/arm-linux-gnueabihf/libfm:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/odroid/.rvm/bin
```

I'm not sure what `/usr/lib/arm-linux-gnueabihf/libfm` does, but we'll worry about that later.  Let's open `tmux` and check our `$PATH` again.

```
tmux
echo $PATH
/home/odroid/.rvm/gems/ruby-2.2.0/bin:/home/odroid/.rvm/gems/ruby-2.2.0@global/bin:/home/odroid/.rvm/rubies/ruby-2.2.0/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/odroid/.rvm/bin:/home/odroid/.rvm/bin:/home/odroid/.rvm/bin
```

Clearly, we have a problem. The `/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/odroid/.rvm/bin` is OK, it's all that other stuff that make you wonder, "Why doesn't that show up when I'm not running tmux?" and "Why does `/home/odroid/.rvm/bin` show up twice?"

The second question is easy to answer.  It's because when you open Tmux, you open another shell inside that shell.  In fact if you ran `bash` inside of `bash` inside of `bash`, `/home/odroid/.rvm/bin` would show up three different times.  Understandibly, we don't want that, and we should probably fix it.  This means the instructions on this page need to be modified.  Perhaps that path we added should be exported to `~/.bashrc` instead of `~/.profile`. (It probably should.)

TODO: Fix Ruby's path.

The first question is a little bit more complex.  How did we get '/home/odroid/.rvm/gems/ruby-2.2.0/bin:/home/odroid/.rvm/gems/ruby-2.2.0@global/bin:/home/odroid/.rvm/rubies/ruby-2.2.0/bin` prefixed to the `$PATH`?  It's one that I should look up the answer too. So yeah, we should probably fix this. page.

TODO: FIX Ruby's path on PATH.  This might be the solution but I'm have some trouble understanding what they mean. http://unix.stackexchange.com/questions/124528/rvm-tmux-duplicate-entries-in-path

Other than than, `ruby`, `irb`, `rvm`, `gem`, and `jruby` should be read to use.

TODO: Show examples of how to use Ruby.

## Updating Ruby and the Gems

To update Ruby whenever a new version comes out, run `rvm get stable`.

To update the installed gems, run `gem update --system`

## Gems worth installing

TODO: Explain what at gem is.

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
* http://jekyllrb.com/
* http://jekyllrb.com/docs/deployment-methods/