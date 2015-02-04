__Node.js__, or just __Node__, is an open source, cross-platform runtime environment for server-side and networking applications. Node.js applications are written in [JavaScript](JavaScript), and can be run within the Node.js runtime on most operating systems.

## Installing Node
Node requires [GCC](GCC), [Make](Make), and [Python](Python).  If you are using [Linux](Linux), you should already have these things.

```
cd ~/Software
curl -SL http://nodejs.org/dist/v0.10.36/node-v0.10.36.tar.gz | tar xzv
cd node-v0.10.36/
./configure --without-snapshot --dest-cpu=arm --with-arm-float-abi=hard --prefix=/opt && make && sudo make install && sudo  ldconfig
```

The arguments for the `./compile` step are required to compile it and not get a segmentation fault when you run `node` in the shell on Odroid, although `--prefix` is optional.  I just chose to put it in the `/opt` directory.

## So what is Node?

Node is basically [JavaScript](JavaScript) which you can run like any other programming lanugage that uses a [REPL](REPL) shell.  It's actually written in [C++](C++) but is programmed to behave like JavaScript.  Basically, if you have ever used the text console inside of Google Chrome to debug a webpage or to tinker with JavaScript elements, that's pretty much what Node does, only without the browser.

TODO: Show some code examples.

## NPM

TODO: Explain what NPM does.

## Popular NPM packages

TODO: Explain what NPM packages are, which ones are popular and why they are so.

## See Also
* [JavaScript](JavaScript)
* [JSON](JSON)
* [Webkit](Webkit)
* [CoffeeScript](CoffeeScript)
* [Google Chrome](Google Chrome)
* [Ruby](Ruby)
* [OCAML](OCAML)
* [Haxe](Haxe)
* [Less](Less)
* [REPL](REPL)

## External Links
* http://nodejs.org/
* https://github.com/joyent/node
* https://www.npmjs.com/
* http://forum.odroid.com/viewtopic.php?f=52&t=6548 - Fixing the Segmentation Fault bug for Node on ODroid