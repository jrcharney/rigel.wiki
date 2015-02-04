__libgcrypt__ is is a general purpose cryptographic library based on the code from [GnuPG](GnuPG). It provides functions for all cryptograhic building blocks: symmetric ciphers (AES, DES, Blowfish, CAST5, Twofish, Arcfour), hash algorithms (MD4, MD5, RIPE-MD160, SHA-1, TIGER-192), MACs (HMAC for all hash algorithms), public key algorithms (RSA, ElGamal, DSA), large integer functions, random numbers and a lot of supporting functions. 

Basically a whole buch of encryption stuff needed for a secure connection.  If you are using something like [Weechat](Weechat) it is necessary.

## Install Instructions
`libgcrypt` requires `libgpg-error`.  We'll install that too, while we are here.

```
cd ~/Software
curl -SL ftp://ftp.gnupg.org/gcrypt/libgpg-error/libgpg-error-1.17.tar.bz2 | tar xjv
libgpg-error-1.17/
./configure && make && sudo make install && sudo ldconfig
cd ..
curl -SL ftp://ftp.gnupg.org/gcrypt/libgcrypt/libgcrypt-1.6.2.tar.bz2 | tar xjv
cd libcrypt-1.6.2/
./configure && make && sudo make install && sudo ldconfig
cd ..
```

There's pretty much nothing else to do with this except install it and let whatever program that needs it run it.

## See Also
* [GnuPG](GnuPG)
* [GnuTLS](GnuTLS)

## External Links
* https://www.gnupg.org/
* https://www.gnupg.org/download/index.html