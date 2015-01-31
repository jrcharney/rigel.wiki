__libgcrypt__ is is a general purpose cryptographic library based on the code from [GnuPG](GnuPG). It provides functions for all cryptograhic building blocks: symmetric ciphers (AES, DES, Blowfish, CAST5, Twofish, Arcfour), hash algorithms (MD4, MD5, RIPE-MD160, SHA-1, TIGER-192), MACs (HMAC for all hash algorithms), public key algorithms (RSA, ElGamal, DSA), large integer functions, random numbers and a lot of supporting functions. 

Basically a whole buch of encryption stuff needed for a secure connection.  If you are using something like [Weechat](Weechat) it is necessary.

## Install Instructions
```
cd ~/Software
curl -SL ftp://ftp.gnupg.org/gcrypt/libgcrypt/libgcrypt-1.6.2.tar.gz | tar xzv
cd libcrypt-1.6.2/
./configure && make && sudo make install && sudo ldconfig
```

There's pretty much nothing else to do with this except install it and let whatever program that needs it run it.

## See Also
* [GnuPG](GnuPG)

## External Links
* ftp://ftp.gnupg.org/gcrypt/libgcrypt/