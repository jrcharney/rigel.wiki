__GnuTLS__, the GNU Transport Layer Security library, is a secure communications library implementing the SSL, TLS and DTLS protocols and technologies around them. It provides a simple C language application programming interface (API) to access the secure communications protocols as well as APIs to parse and write X.509, PKCS #12, OpenPGP and other required structures. It is aimed to be portable and efficient with focus on security and interoperability. 

## Installation
GnuTLS requires two libraries: [libnettle](libnettle) (crypto back-end) (__NOT VERSION 3.O!__, 2.7.1 or older at this time.) and [gmplib](gmplib) (arithmetic library).

GnuTLS could also use these optional libraries, which would probably be a good idea to install anyway.
* [libtasn1](libtasn1) ASN.1 parsing - a copy is included in GnuTLS
* [zlib](zlib) for compression (This is already installed if you have Debian)
* [p11-kit](p11-kit) for PKCS #11 support
* [trousers](trousers) for TPM support
* [libunbound](libunbound) for DNSSEC/DANE functionality

```
cd ~/Software
curl -SL ftp://ftp.gnutls.org/gcrypt/gnutls/v3.3/gnutls-3.3.12.tar.xz | tar xJv
cd gnutls-3.3.12/
./configure && make && sudo make install && sudo ldconfig
```

## See Also
* [LibGCrypt](libgcrypt)
* [GnuPG](GnuPG)

## External Links
* http://www.gnutls.org/