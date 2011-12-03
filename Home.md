**DragonSRP** is a C++ implementation of the Stanford [Secure Remote Password protocol](http://srp.stanford.edu) (version 6a) SRP. DragonSRP is a **reusable library** which is especialy designed to be easily used without sacrificing security.

DragonSRP is modular - there are interfaces for providing hashfunction, mathematical functions, user lookup and random number generation. Currently a fully working implementation of this interfaces is provided using basic OpenSSL library functions.

If you dont linke OpenSSL you can easily write your own imlementation (class) of **MathInterface**, **HashInterface** and **RandomInterface**.

# Compilation
just run `make` (you need **libopenssl-dev** libraries!)

if you want to build **rfc_test** app then `make -f Makefile.test clean` and `make -f Makefile.test`

# Examples
examples are in the **/app** folder (no special configuration needed)

**create_user** - you first run this; program does this {username; password}->{username; salt; verificator}

**server_test** - server

**client_test** - client

**rfc_test** - test library against RFC5054 Appendix B vectors (you need to use **Makefile.test** to build this)

the result of these examples is that you get a shared session secret (session key)

# References
[Secure Remote Password protocol](http://srp.stanford.edu) 

[SRP documentation](http://srp.stanford.edu/doc.html) - **very good**

[Javascript onlnie demo](http://srp.stanford.edu/demo/demo.html) - usually works in firefox only

[RFC2945](http://www.ietf.org/rfc/rfc2945.txt)

[RFC5054](http://www.ietf.org/rfc/rfc5054.txt)

[English Wikipedia Article - SRP](http://en.wikipedia.org/wiki/Secure_remote_password_protocol)