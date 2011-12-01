DragonSRP is a C++ implementation of the Stanford [Secure Remote Protocol](http://srp.stanford.edu) (version 6a) SRP.

DragonSRP is modular - there are interfaces for providing hashfunction, mathematical functions, user lookup and random number generation. Currently a fully working implementation of this interfaces is provided using basic OpenSSL library functions.

If you dont linke OpenSSL you can easily write your own imlementation (class) of MathInterface, HashInterface and RandomInterface.