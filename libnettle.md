__Nettle__, or __libnettle__, is a cryptographic library that is designed to fit easily in more or less any context: In crypto toolkits for object-oriented languages (C++, Python, Pike, ...), in applications like LSH or [GnuPG](GnuPG), or even in kernel space.

## Installation Instructions
It might be a good idea to install [gmplib](gmplib) first.  (Correct me if I'm wrong about that.)

We install version 2.7.1 as [GnuTLS](GnuTLS) does not support version 3.0 yet.

```
cd ~/Software
curl -SL https://ftp.gnu.org/gnu/nettle/nettle-2.7.1.tar.gz | tar xvz
cd nettle-2.7.1
./configure && make && sudo make install && sudo ldconfig
```

## See also
* [GnuTLS](GnuTLS)
* [gmplib](gmplib)
* [libgcrypt](libgcrypt)
* [GnuPG](GnuPG)

## External Links
* http://www.lysator.liu.se/~nisse/nettle/