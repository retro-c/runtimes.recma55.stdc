# Retro ECMA-55-compliant Minimal BASIC Interpreter

**Endeavor: Retro-C**  
**Repository: \<[http://source.retro-c.net/runtimes.recma55.stdc](http://source.retro-c.net/runtimes.recma55.stdc)\>**  
**Version: 1.3.0**  
**Environments: C90 [ TCC ], ASCII-CP**  
**Compliance: Retro-Frame 1.1**  
**License: MIT (see `LICENSE`)**  

Copyright (c) 2026 Ingo Boehmer \<ingo@retro-leisure.net\>

All product names, logos, and brands are property of their respective owners.


## Contents

1. Overview

2. How to build an executable from the source

3. Optional compile macros

4. Usage

5. Security

6. References


## 1. Overview

This repository contains the source code of an ECMA-55-compliant Minimal BASIC
interpreter (RECMA55) written in Standard C (C90). As this is about retro
programming, the benefit may be limited.

After build, the program can be run from the command line in order to execute
Minimal BASIC program files. A couple of ECMA-55-compliant **Minimal BASIC Test
Programs** and **Minimal BASIC Demo Programs** are provided by Retro-BASIC.

Development of this software is subject to Retro-C and complies to the
**Retro-Frame Common Documentation**.


## 2. How to build an executable from the source

The build of an executable from the source requires control files (e.g. build,
project and/or configuration files) depending on your development environment.

You may, of course, create your own control files and include the source file
from `/src/` in order to build an executable. However, there are some control
files for selected development environments provided in `/build/`.

### GCC / GNU make

If you have the GNU Compiler Collection (GCC) and the GNU make utility
installed, change to the directory `/build/gcc/` and run the make utility (i.e.
by typing `make`) in order to process the file `/build/gcc/Makefile`.

The following targets may be passed as an argument to `make`:

* `debug` will build a debug version stored in `/build/gcc/debug/`.

* `release` will build a release version stored in `/build/gcc/release/`.

* `clean` will delete all existing build files.

If no explicit targets are specified, both, the debug and the release version,
will be built.

### Visual Studio

If you have Visual Studio installed, you may simply open one of the provided
solution files (`/build/Visual Studio <version>/recma55.sln` respectively
`/build/Visual Studio <version>/recma55.slnx`). Each solution file is
implicitly linked to a Visual Studio project file (`recma55.vcxproj`).
Unfortunately, this file depends on two local prerequisites:

* Windows SDK and
* Platform toolset

While the platform toolset is related to the Visual Studio version, the Windows
SDK depends on the Windows version.

The project files provided match to specific Visual Studio versions (i.e. by
having the respective platform toolset versions configured). Choose the folder
of the Visual Studio version you are using.

If the Windows SDK version does not match, the build may fail with the
following error: "The Windows SDK version x.y was not found. [...]". In this
case, you may change the SDK version by right-clicking on the solution
respective project name (i.e. `recma55`) and then selecting "Retarget solution"
("SDK-Version neu ausrichten" in German). You may choose any target platform
version which is offered.

### Visual Studio / Visual C++ 6

If you are using Visual Studio 6 respectively Visual C++ 6, you may open the
workspace file `/build/Visual Studio 6/recma55.dsw`.

### Turbo C

If you have the Borland Turbo C compiler installed, make sure that `TCC.EXE`
and `TLINK.EXE` are located in the same directory, that all include files are
located in the sub-directory `INCLUDE/`, that all library files are located in
the sub-directory `LIB/` and that the startup code file C0H.OBJ is located
either in the directory itself or the sub-directory `LIB/` (this should always
be given after installation).

Change to the directory `/build/TC/` and run the batch file `BUILD.BAT` passing
the Turbo C directory (see above) as the one and only argument (for example
`BUILD C:\TC\`).

Two executables are created: a debug version stored in `/build/TC/DEBUG/` and
a release version stored in `/build/TC/RELEASE/`.


## 3. Optional compile macros

The following macros will be recognized at compile-time and may be used to
control the desired output:

* `RECMA55_FLOAT` instructs to use the type `float` rather than `double` for
  the floating point numbers. Note that in either case, the standard functions
  from the `math.h` library are used which always use the `double` type (i.e.
  type conversion will take place here if `float` is used).

* `RECMA55_OPTION_PREFIX_SLASH` instructs to use a slash or solidus '/' rather
  than a dash or hyphen-minus '-' as a command line option prefix.

Usually, such a macro can be defined using the compiler argument `-D<macro>`.


## 4. Usage

After build, run RECMA55 from the command line:

`RECMA55 [ <option> ]* [ -- ] [ <input-file> ]`

Arguments

* `<input-file>` ECMA-55 compliant Minimal BASIC program

Options

* `-SECURITY=<level>` sets the security level to HIGH, MEDIUM, LOW or INSECURE
  (see section 5, default is MEDIUM). If multiple security options are given,
  the highest level is chosen.

* `-FULLCHAR` allows usage of the full native character set. Note that when a
  string is entered on an `INPUT` statement, it may be necessary to enclose the
  string in double-quotes.

* `-BATCH` enables batch processing (non-interactive mode), which suppresses
  the prompt on input and immediately fails on invalid input.

* `-NOBANNER` inhibits output of the banner at program start.

* `-INFO` outputs floating point number characteristics.

* `-LICENSE` outputs license text.

The options are not case sensitive.


## 5. Security

See the **Retro-Frame Common Documentation** guidelines for general security
aspects of retro programming and a specification of the security levels.

### Security level *HIGH*

The security level *HIGH* would require that security is explicitly considered
strong by current standards. As this is not the case for the current version
of RECMA55, this security level is not supported. Thus, if explicitly selected
by command line option (see section 4), the program execution will fail.

### Security level *MEDIUM*

By default, RECMA55 runs on security level *MEDIUM* (i.e. security has been
taken into account is not explicitly considered strong by current standards).

As a consequence, the function `RND` and the statement `RANDOMIZE` are not
available. If one of these appears during load of a BASIC program, the load
continues but the program is not executed (a security alert is printed
instead).

### Security level *LOW*

By command line option (see section 4), the security level may be set to *LOW*.

In this case, all functions and statements according to the ECMA-55 Minimal
BASIC standard are executed but you should be aware of the following potential
security risk:

A pseudo-random number generator (PRNG) is provided by the function `RND` and
the statement `RANDOMIZE`. This feature is implemented by the Standard C
functions `rand()` respective `srand()`, using the current time provided by the
function `time()` as seed or, if this function call fails, a seed provided by
user input.

These functions are not cryptographically secure. The user must not rely on the
randomness of the output and consider that the generated random numbers may
reveal the system time.

### Security level *INSECURE*

By command line option (see section 4), the security level may be set to
*INSECURE*.

This will have the same effect than security level *LOW*. As no insecure
operations are ever executed, no warnings or confirmations will occur.


## 6. References

### ECMA-55 Minimal BASIC

European Computer Manufacturers Association: ECMA-55 Minimal BASIC standard
(withdrawn), January 1978, see
\<[https://ecma-international.org/publications-and-standards/standards/ecma-55/](https://ecma-international.org/publications-and-standards/standards/ecma-55/)\>.

### Minimal BASIC Demo Programs

Retro-BASIC: ECMA-55 Minimal BASIC Demo Programs, see
\<[http://source.retro-basic.net/ecma55.demo](http://source.retro-basic.net/ecma55.demo)\>.

### Minimal BASIC Test Programs

Retro-BASIC: ECMA-55 Minimal BASIC Test Programs, see
\<[http://source.retro-basic.net/ecma55.test](http://source.retro-basic.net/ecma55.test)\>.

### Retro-Frame Common Documentation

Retro-Frame: Retro-Frame Common Documentation, see
\<[http://source.retro-frame.net/common](http://source.retro-frame.net/common)\>.
