Any directory in `src/mariadb` is bush (**bu**ild **sh**ell). If there is `src/mariadb/10.4` enter bush using:

```
bush 10.4
```

This starts screen session and sets shell HOME to `src/mariadb/10.4`. To reenter already running 10.4 bush after disconnect just use again:

```
bush 10.4
```
This recovers your existing screen session for 10.4 bush and disconnects it from other terminal (if any).

### What can you do under bush
Build is very easy. Any build commands work from _any_ working directory. Here are some commands related to build:

* prepare, prepare_sn, prepare_snow: run configure stage of CMake (some -D option sets for cmake)
* nprepare, nprepare2, nprepare3, clprepare: equivalent of the above, only for Ninja instead of Make
* make, makez: build source

Now in detail.

#### prepare
Configures debug build. Any prepare* command can get some additional compilation flags from `~/compiler_flags` and `~/profile_flags` if any exist (remember ~ is bush directory now). Any prepare* command can take plugin list to exclude from `~/plugin_exclude`.

Build directory location is taken from `$build`, it defaults to `~/build`.

### prepare_sn
Just some dirty command to experiment with SNOW builds. It was based on inital settings supplied from SNOW.

### prepare_snow
SNOW release build how it should look finally.

### nprepare
Equivalent for `prepare` using Ninja build system. It is recommended to use Ninja instead of Make during the experimentation. Use Make only for testing final result. Just alias of:

```
ninja_opts prepare
```

### nprepare2
Equivalent for `prepare_sn` using Ninja build system. Alias of:

```
ninja_opts prepare_sn
```

### nprepare3
Equivalent for `prepare_snow` using Ninja build system. Alias of:

```
ninja_opts prepare_snow
```

### clprepare
Equivalent for `prepare` using Ninja build system and clang. Alias of:

```
ninja_clang_opts prepare
```

### make, makez

`make` just builds source in previously prepared build directory. 


### 