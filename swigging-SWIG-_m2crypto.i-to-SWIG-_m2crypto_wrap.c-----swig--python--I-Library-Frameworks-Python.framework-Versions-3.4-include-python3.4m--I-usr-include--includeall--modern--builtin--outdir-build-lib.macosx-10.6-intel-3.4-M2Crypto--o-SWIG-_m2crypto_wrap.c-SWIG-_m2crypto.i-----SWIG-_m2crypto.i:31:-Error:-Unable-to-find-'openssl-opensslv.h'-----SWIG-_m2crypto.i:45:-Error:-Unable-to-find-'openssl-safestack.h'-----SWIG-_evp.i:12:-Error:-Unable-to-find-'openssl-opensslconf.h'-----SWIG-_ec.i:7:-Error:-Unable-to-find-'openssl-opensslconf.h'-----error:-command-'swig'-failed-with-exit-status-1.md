> 
swigging SWIG/_m2crypto.i to SWIG/_m2crypto_wrap.c
    swig -python -I/Library/Frameworks/Python.framework/Versions/3.4/include/python3.4m -I/usr/include -includeall -modern -builtin -outdir build/lib.macosx-10.6-intel-3.4/M2Crypto -o SWIG/_m2crypto_wrap.c SWIG/_m2crypto.i
    SWIG/_m2crypto.i:31: Error: Unable to find 'openssl/opensslv.h'
    SWIG/_m2crypto.i:45: Error: Unable to find 'openssl/safestack.h'
    SWIG/_evp.i:12: Error: Unable to find 'openssl/opensslconf.h'
    SWIG/_ec.i:7: Error: Unable to find 'openssl/opensslconf.h'
    error: command 'swig' failed with exit status 1

Solution:

LDFLGAS="-L/usr/local/opt/lib" CFLAGS="-I/usr/local/opt/openssl/include" SWIG_FEATURES='-includeall -I/usr/local/opt/openssl/include' pip install crxmake