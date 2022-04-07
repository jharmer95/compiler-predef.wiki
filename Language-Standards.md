# Language Standards

A list of pre-defined values as defined in the language standard document(s).

Pages:

* [Home](Home)
* Compiler Identification
* Language Standards (this page)
  * [Language Features](#c++-standard-language-features)
* Standard Libraries
  * Library Features
* Other Standards
* Operating Systems
* Architectures
* Misc.

## C (ISO 9899)

| Standard | Macro | Macro Value |
| -------- | ----- | ----------- |
| ANSI C / C89 (ANSI X3.159-1989) | `__STDC__` | (defined) |
| C90 (ISO/IEC 9899:1990) | `__STDC__` | (defined) |
| ISO C / C94 (ISO/IEC 9899-1:1994) | `__STDC_VERSION__` | `199409L` |
| C99 (ISO/IEC 9899:1999) | `__STDC_VERSION__` | `199901L` |
| C11 (ISO/IEC 9899:2011) | `__STDC_VERSION__` | `201112L` |
| C17 / C18 (ISO/IEC 9899:2018) | `__STDC_VERSION__` | `201710L` |
| C2X / C23 (ISO/IEC 9899:2023)* | `__STDC_VERSION__` | `>= 202000L` (TBD) |

\* C2X / C23 has not yet been fully ratified by the C ISO committee

**NOTE:** Microsoft's C compiler does **not** conform to the C99 standard and provides many extensions on top of C89. If using this compiler, you _must_ add the flag `/Za` to disable C89 extensions before `__STDC__` will be defined. Additionally, `__STDC_VERSION__` will only be defined if the C standard is set using a flag like `/std:c11` or `/std:c17` (`/Za` is not compatible or needed with these flags). Setting the C standard with the `std` flag is only available for Visual Studio 2019 (16.8) and newer.

## C++ (ISO 14882)

| Standard | Macro | Macro Value |
| -------- | ----- | ----------- |
| ISO C++ / C++98 (ISO/IEC 14882:1998) | `__cplusplus` | `199711L` |
| C++03 (ISO/IEC 14882:2003)* | `__cplusplus` | `199711L` |
| C++11 (ISO/IEC 14882:2011) | `__cplusplus` | `201103L` |
| C++14 (ISO/IEC 14882:2014) | `__cplusplus` | `201402L` |
| C++17 (ISO/IEC 14882:2017) | `__cplusplus` | `201703L` |
| C++20 (ISO/IEC 14882:2020) | `__cplusplus` | `202002L` |
| C++23 (ISO/IEC 14882:2023)\*\* | `__cplusplus` | `>= 202100L` (TBD) |

\* C++03 is considered a "bug fix" for C++98 and therefore compilers treat C++98 and C++03 as the same\
\*\* C++23 has not yet been fully ratified by the C++ ISO committee

**NOTE:** If using Microsoft's Visual C++ compiler (MSVC), you _must_ add the flag `/Zc:__cplusplus` to get an accurate value of the `__cplusplus` macro. Otherwise it will always define it as `199711L` (C++98). This flag is only available for Visual Studio 2017 and newer.

### C++ Standard Language Features

As of C++20, C++ compilers must define macros to test whether a particular language feature is supported by a compiler (though often these macros existed before or have been "back-ported" to older standards). For the similar tests regarding C++ standard library features, see [here](Standard-Libraries#c++-standard-library-features).

#### C++ Attributes

| Attribute | C++ Standard | Macro | Value |
| --------- | ------------ | ----- | ----- |
| `[[carries_dependency]]` | C++11 | `__has_cpp_attribute(carries_dependency)` | `200809L` |
| `[[deprecated]]` | C++14 | `__has_cpp_attribute(deprecated)` | `201309L` |
| `[[fallthrough]]` | C++17 | `__has_cpp_attribute(fallthrough)` | `201603L` |
| `[[likely]]` | C++20 | `__has_cpp_attribute(likely)` | `201803L` |
| `[[maybe_unused]]` | C++17 | `__has_cpp_attribute(maybe_unused)` | `201603L` |
| `[[no_unique_address]]` | C++20 | `__has_cpp_attribute(no_unique_address)` | `201803L` |
| `[[nodiscard]]` | C++17 | `__has_cpp_attribute(nodiscard)` | `201603L` |
| `[[nodiscard("reason")]]` | C++20 | `__has_cpp_attribute(nodiscard)` | `201907L` |
| `[[noreturn]]` | C++11 | `__has_cpp_attribute(noreturn)` | `200809L` |
| `[[unlikely]]` | C++20 | `__has_cpp_attribute(unlikely)` | `201803L` |
