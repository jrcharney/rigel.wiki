__OCAML__ or __Objective CAML__ is the main implementation of the __CAML__ (Categorical Abstract Machine Language) Programming language.  It more related to [Lisp](Lisp) than [Perl](Perl).  OCAML was created by Xavier Leroy.

For our usage, OCAML is required for us to use [Haxe](Haxe) which has a version for ARM intended for Raspberry Pi but more than likely will work for ODroid.

## Installing OCAML
Much like how installed [Ruby](Ruby) using RVM, to install OCAML we need to use __OCAMLBrew__.  And much like `gem` is used to manage Ruby packages, __OPAM__ does the same with OCAML packages.

OCAMLBrew will "bootstrap" a new OCAML environment with OPAM from source without a preinstallation of OCAML or OPAM.  (Hopefully this means it will install OCAML and OPAM.)  Assuming you have `curl` and `m4` installed (which you probably have), you can get going by typing
```
curl -kL https://raw.github.com/hcarty/ocamlbrew/master/ocamlbrew-install | env OCAMLBREW_FLAGS="-r" bash
```

TODO: Try to find a way to make that curl command more verbose.  What's going on?!  (Silent waiting.)



## See Also
* [Haxe](Haxe)
* [Ruby](Ruby)
* [Perl](Perl)
* [Lisp](Lisp)
* [Node](Node)

## External Links
* https://ocaml.org/
* http://try.ocamlpro.com/
* https://github.com/ocaml/ocaml - OCAML on GitHub
* https://opam.ocaml.org/
* https://github.com/ocaml/opam - OPAM on GitHub
* https://github.com/hcarty/ocamlbrew - OCAMLBrew
* http://caml.inria.fr/ocaml/release.en.html
