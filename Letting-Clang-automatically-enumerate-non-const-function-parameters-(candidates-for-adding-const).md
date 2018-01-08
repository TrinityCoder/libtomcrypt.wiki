When we are trying to find all functions inside the project which are passed
non-const pointers but const pointers would be sufficient, we can use Clang to enumerate
these functions - we do not have to search for them by hand!

# 1) Generate the `compile_commands.json` file

We will use the `clang-tidy` utility, however we need the _compilation database_ first - in other words,
we need the `compile_commands.json` for all the library's source files.

I have put together some poor _CMakeLists.txt_ file to generate it for us... [CMakeLists.txt](https://gist.github.com/TrinityCoder/5f29145d9ef84c7040fc97d60a90ab02#file-cmakelists-txt).

You can download this file right to the root folder of _libtomcrypt_. Also create a `build/` folder there,
`cd` into it and run `cmake`:

```sh
curl https://gist.githubusercontent.com/TrinityCoder/5f29145d9ef84c7040fc97d60a90ab02/raw/00b32a59595e1c621e2a446fcf7a20dad3e5cf47/CMakeLists.txt > CMakeLists.txt
mkdir build && cd build
cmake -DLTC_DEBUG=1 -DIGNORE_SPEED=1 -DLTC_SMALL=1 -DLTM_DESC=1 -DUSE_LTM=1 ..
```

# 2) Run the `clang-tidy` command to find functions

When `cmake` finishes (I hope successfully), we got the `compile_commands.json` file. Now, `cd` back
to the root _libtomcrypt_ directory and run the following command:

```sh
#!/bin/bash

clang-tidy '-checks=-*,readability-non-const-parameter' \
            -p=build/ \
           '-header-filter=.*' \
           $(find ./src/ -type f -name "*.c" | xargs)

# To order clang-tidy to fix the problems right away, run this
# exact same command, only add the "-fix" command line switch
```

(maybe put this shell command into a `.sh` file first and `chmod +x` to avoid problems with those newlines...)

# 3) Output of the `clang-tidy` finder

This command will run for at most 30 seconds. When I ran it on the `develop` branch, it reported 27 warnings
(= __27 cases where function was taking non-const pointer parameter but const would be sufficient__). This is a short excerpt from the output:

```c
/home/mirek/github/libtomcrypt/src/ciphers/skipjack.c:122:61: warning: pointer parameter 'key' can be pointer to const [readability-non-const-parameter]
static unsigned ig_func(unsigned w, int *kp, unsigned char *key)
                                             ~~~~~~~~       ^
                                             const 
/home/mirek/github/libtomcrypt/src/ciphers/idea.c:107:82: warning: pointer parameter 'm_key' can be pointer to const [readability-non-const-parameter]
static int _process_block(const unsigned char *in, unsigned char *out, ushort16 *m_key)
                                                                       ~~~~~~~~  ^
                                                                       const 
/home/mirek/github/libtomcrypt/src/ciphers/camellia.c:196:36: warning: pointer parameter 'in' can be pointer to const [readability-non-const-parameter]
static void rot_128(unsigned char *in, unsigned count, unsigned char *out)
                    ~~~~~~~~       ^
                    const 
/home/mirek/github/libtomcrypt/src/ciphers/kseed.c:239:41: warning: pointer parameter 'K' can be pointer to const [readability-non-const-parameter]
static void rounds(ulong32 *P, ulong32 *K)
                               ~~~~~~~  ^
                               const 
/home/mirek/github/libtomcrypt/src/ciphers/twofish/twofish.c:240:80: warning: pointer parameter 'M' can be pointer to const [readability-non-const-parameter]
static void h_func(const unsigned char *in, unsigned char *out, unsigned char *M, int k, int offset)
                                                                ~~~~~~~~       ^
                                                                const 
```
# 4) Automatically fixing all found cases

And now comes the best - not only we were able to use `clang-tidy` to look up the functions we were looking for,
but we can actually order `clang-tidy` to automatically fix all those found cases (= to add the `const` keyword at
appropriate places). __The only think you have to do for it is to run the `clang-tidy` command again, again with all those switches, but add one more: the `-fix` switch.__ This will instruct `clang-tidy` to immediately fix all the
cases it finds!