# Pre-defined C & C++ Compiler Macros

An all-in-one source for finding the pre-defined values set by C and C++ compilers.

Pages:

* Home (this page)
* Compiler Identification
* [Language Standards](Language-Standards)
  * [Language Features](Language-Standards#c-standard-language-features)
* Standard Libraries
  * Library Features
* Other Standards
* Operating Systems
* Architectures
* Misc.

## Introduction

Compilers of both the C and C++ programming languages define some values by default, depending on certain criteria, in addition to those defined by the user.

These default values include:

* Values required by the language standard (ex. `__cplusplus` if compiling C++ code)
* Optional values within a compiler standard (i.e. experimental feature flags)
* Values used to indicate which compiler or compiler family is being used
* Values used to indicate which version of the compiler is being used
* Values used to convey information about the host and/or target platform/architecture (ex. _Is this code running on ARM?_)
* Values intrinsic to the compiler for other purposes (ex. _Are non-standard extensions allowed?_)

While a compiler _should_ have a good source of documentation that provides information on these values (and you definitely should read your compiler's documentation if you need anything beyond the basic flags), it can be difficult to keep track of them all, especially if you are using multiple compilers or compiling for multiple platforms.

That's where this wiki comes in, offering a central location for information on compilers and their pre-defined values and being open for community contribution.
Hopefully, it will help C and C++ developers to write portable code and enable them to take advantage of their compilers.
