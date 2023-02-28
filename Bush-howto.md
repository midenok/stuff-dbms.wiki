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
Build is very easy. Any build commands work from _any_ working directory! Here are some commands related to build:

* prepare, prepare_sn, prepare_snow: run configure stage of CMake (some -D option sets for cmake)
* nprepare, nprepare2, nprepare3, clprepare: equivalent of the above, only for Ninja instead of Make
* make, makez: build source
* initdb: initalize database
* run, runrr, rund: run server
* cmake, git: easy wrappers for CMake, git
* cmgrep: explore CMakeCache.txt easily

Now in detail.

#### prepare
Configures debug build. Any prepare* command can get some additional compilation flags from `~/compiler_flags` and `~/profile_flags` if any exist (remember ~ is bush directory now). Any prepare* command can take plugin list to exclude from `~/plugin_exclude`.

Build directory location is taken from `$build`, it defaults to `~/build`. Any additional parameters supplied to `prepare` are passed to `cmake`.

#### prepare_sn
Just some dirty command to experiment with SNOW builds. It was based on inital settings supplied from SNOW.

#### prepare_snow
SNOW release build how it should look finally.

#### nprepare
Equivalent for `prepare` using Ninja build system. It is recommended to use Ninja instead of Make all time during the work as Make is slower and buggy. Use Make only for testing final result. Just alias of:

```
ninja_opts prepare
```

#### nprepare2
Equivalent for `prepare_sn` using Ninja build system. Alias of:

```
ninja_opts prepare_sn
```

#### nprepare3
Equivalent for `prepare_snow` using Ninja build system. Alias of:

```
ninja_opts prepare_snow
```

#### clprepare
Equivalent for `prepare` using Ninja build system and clang. Alias of:

```
ninja_clang_opts prepare
```

#### make, makez

`make` just builds previously prepared build directory. This command is wrapper over GNU Make and Ninja, so use it for both build systems. If there is something to build in current directory the current directory is used, otherwise directory under location of `$build` is used (`~/build`). Any parameters supplied to bush `make` are passed to GNU make command (or ninja).

`makez` is alias of
```
make -j$(nproc)
```
which uses maximum number of processors in the system.

#### initdb

Initializes server database under `~/data`

#### run, runrr, rund

Run server instance under `~/data`. `runrr` runs it under `rr`; `rund` runs it under `gdb`.

#### Easy wrappers `git`, `cmake`
`git` works from any current working directory. If it is not inside the source tree then `$src` is used (`~/src`). Same applies for `cmake`, but for `$build`. Note you don't have to specify the source location for `cmake`.

#### cmgrep
Do `grep -i` on `$build/CMakeCache.txt`:
``` 
cmgrep ()
{
    grep -i "$@" "${build}/CMakeCache.txt"
}
```
### Typical locations of bush

#### ~/src
Source working tree, pointed by `$src`
#### ~/build
Build directory, pointed by `$build`
#### ~/build/opt
Installation directory, pointed by `$opt`
#### ~/data
Database location
#### ~/tmp
Temporary files
#### ~/log
Log files (for running mtr tests)

### A note on linked install
Running `make install` does not copy binaries but instead makes symbolic links, this is done via [ln-install wrapper](https://github.com/midenok/ln-install). F.ex. you changed some source file, you just run `makez` and you can already test your instance.

### Examples of usage
#### Build and run debug
```
clprepare
makez install
initdb
rund
```
Then Ctrl+C and put any breakpoints, etc.
#### Check release build
Assuming you already have `~/data` initialized with `initdb`:
```
(nprepare3 && makez -v install && mp -q) 2>&1 | tee ~/log/build.log
```
### How to explore bush
Use `type` to look what any command does. See `~/env.sh` for more commands.