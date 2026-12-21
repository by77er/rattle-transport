# rattle-transport

One trait for [Rattle](https://github.com/anthropics/rattle): `Transport`, a stream of bytes both ways, such as a TCP socket or a TLS
session. Protocols are written for any `Transport`, and whatever carries bytes implements it, so neither needs to know the other.
