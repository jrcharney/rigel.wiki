__GMP__, a.k.a. __gmplib__ or __GNU Multiple Precision Arithmetic Library__, is a free library for arbitrary precision arithmetic, operating on signed integers, rational numbers, and floating-point numbers. There is no practical limit to the precision except the ones implied by the available memory in the machine GMP runs on. GMP has a rich set of functions, and the functions have a regular interface.

The main target applications for GMP are cryptography applications and research, Internet security applications, algebra systems, computational algebra research, etc. 

## Installation instructions
```
cd ~/Software
curl -SL https://gmplib.org/download/gmp/gmp-6.0.0a.tar.xz | tar xJv
cd gmp-6.0.0a
./configure && make && sudo make install && sudo ldconfig
```

## See Also
* [GnuTLS](GnuTLS)
* [libnettle](libnettle)
* [libgcrypt](libgcrypt)
* [GnuPG](GnuPG)

## External Links
* https://gmplib.org/