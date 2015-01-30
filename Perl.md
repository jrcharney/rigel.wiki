__Perl__ is a dynamic programming language created by Larry Wall.  It _practically_ comes with every version of Linux.

## Install Perl 5 on Odroid.
When I say "_practically_", I mean that quite literally on Odroid.  While it does come with the operating system, it does not come with Wheezy apparently. 

Odroid's Debian Wheezy does come with `perl`, but not `perl5`.  We're going to do something I've been eager to do: Install Perl from source for Linux!

I know what you are thinking "There's already perl installed.  It's installed by default."  True, but check the version, and find out where is `perl` or even `perl5`

```
cd ~/Software
curl -SL http://www.cpan.org/src/5.0/perl-5.20.1.tar.gz | tar xzv
cd perl-5.20.1
./Configure -des -Dprefix=/usr/local
make && make test && sudo make install
cd ..
```

This will run as `perl`. Check the version using `perl -v` to be sure.

TODO: Show a program example and how to execute it.

TODO: Find out what perlbrew does. (http://search.cpan.org/~gugod/App-perlbrew/bin/perlbrew)

## See Also
* [GCC](GCC) - `gcc` and `g++`
* [Java](Java)
* [Python](Python)
* [Ruby](Ruby)
* [Node](Node)
* [Haskell](Haskell)
* [OCAML](OCAML)
* [Sed](Sed)
* [Awk](Awk)
* [Bash](Bash)

## External Links
* http://www.perl.org/
* http://www.cpan.org/
* http://www.cpan.org/src/README.html