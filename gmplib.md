__GMP__, a.k.a. __gmplib__ or __GNU Multiple Precision Arithmetic Library__, is a free library for arbitrary precision arithmetic, operating on signed integers, rational numbers, and floating-point numbers. There is no practical limit to the precision except the ones implied by the available memory in the machine GMP runs on. GMP has a rich set of functions, and the functions have a regular interface.

The main target applications for GMP are cryptography applications and research, Internet security applications, algebra systems, computational algebra research, etc. 

## Installation instructions
gmplib's configure file needs to know that it is building for the ARM architecture otherwise it will think you are using some `neon-unknown-linux-gnueabihf` configuration and it will fail to install.

Also to make it happy, conduct a `make check` before doing `sudo make install`. Something about how it wanders about with the compiler.  Reguardless, it wouldn't hurt.

```
cd ~/Software
curl -SL https://gmplib.org/download/gmp/gmp-6.0.0a.tar.xz | tar xJv
cd gmp-6.0.0a
./configure --build=arm && make && make check && sudo make install && sudo ldconfig
```

## See Also
* [GnuTLS](GnuTLS)
* [libnettle](libnettle)
* [libgcrypt](libgcrypt)
* [GnuPG](GnuPG)

## External Links
* https://gmplib.org/
* http://forum.odroid.com/viewtopic.php?f=8&t=9155