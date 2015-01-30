__Node.js__, or just __Node__, is an open source, cross-platform runtime environment for server-side and networking applications. Node.js applications are written in [JavaScript](JavaScript), and can be run within the Node.js runtime on most operating systems.

## Installing Node
Node requires [GCC](GCC), [Make](Make), and [Python](Python).  If you are using [Linux](Linux), you should already have these things.

```
cd ~/Software
curl -SL http://nodejs.org/dist/v0.10.36/node-v0.10.36.tar.gz | tar xzv
cd node-v0.10.36/
./configure && make && sudo make install && sudo ldconfig
```

TODO: There is some necessary step that needs to be done to prevent `node` from SegFaulting on Odroid!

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

## External Links
* http://nodejs.org/
* https://github.com/joyent/node
* https://www.npmjs.com/
* http://forum.odroid.com/viewtopic.php?f=52&t=6548 - Fixing the Segmentation Fault bug for Node on ODroid