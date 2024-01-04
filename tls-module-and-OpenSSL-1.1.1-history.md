# tls module and OpenSSL 1.1.1
Documenting the oddities in the implementation of [tls](https://kamailio.org/docs/modules/devel/modules/tls.html) and OpenSSL 1.1.1 for developers

## Implementation Notes

* `pthreads(7)` functions need to be patched with dlsym—this is due to OpenSSL using pthreads mutexes without the `PROCESS_SHARED` flag
* `SSL *` is allocated in shared memory and used by multiple workers (`SSL_read()`, `SSL_write()`)
* `SSL_CTX *` is replicated on per worker basis—the reason for this not entirely clear
* the random number generator has to be replaced using `RAND_set_random_method()`—again the necessity for this is not clear

## Explanation
TODO

