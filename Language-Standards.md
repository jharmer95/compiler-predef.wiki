# Language Standards

A list of pre-defined values as defined in the language standard document(s).

Pages:

* [Home](Home)
* Compiler Identification
* Language Standards (this page)
  * [Language Features](#c-standard-language-features)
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

As of C++20, C++ compilers must define macros to test whether a particular language feature is supported by a compiler (though often these macros existed before or have been "back-ported" to older standards). For the similar tests regarding C++ standard library features, see [here](Standard-Libraries#c-standard-library-features).

Tables adapted from [this page](https://en.cppreference.com/w/cpp/feature_test) of the great resource, [cppreference.com](https://en.cppreference.com)

#### C++11 Features

| Feature | Macro | Value |
| ------- | ----- | ----- |
| Alias templates | `__cpp_alias_templates` | `200704L` |
| Attributes (see [section below](#c-attributes) for more details) | `__cpp_attributes` | `200809L` |
| `constexpr` | `__cpp_constexpr` | `200704L` |
| Generation of function and variable definitions when needed for constant evaluation (DR) | `__cpp_constexpr_in_decltype` | `201711L` |
| `decltype` | `__cpp_decltype` | `200707L` |
| Delegating constructors | `__cpp_delegating_constructors` | `200604L` |
| Inheriting constructors | `__cpp_inheriting_constructors` | `200802L` |
| Rewording inheriting constructors (DR) | `__cpp_inheriting_constructors` | `201511L` |
| List-initialization and `std::initializer_list` | `__cpp_initializer_lists` | `200806L` |
| Lambda expressions | `__cpp_lambdas` | `200907L` |
| Non-static data member initializers | `__cpp_nsdmi` | `200809L` |
| Range-based `for` loop | `__cpp_range_based_for` | `200907L` |
| Raw string literals | `__cpp_raw_strings` | `200710L` |
| ref-qualifiers | `__cpp_ref_qualifiers` | `200710L` |
| Rvalue reference | `__cpp_rvalue_references` | `200610L` |
| `static_assert` | `__cpp_static_assert` | `200410L` |
| Dynamic initialization and destruction with concurrency | `__cpp_threadsafe_static_init` | `200806L` |
| New character types (`char16_t` and `char32_t`) | `__cpp_unicode_characters` | `200704L` |
| Unicode string literals | `__cpp_unicode_literals` | `200710L` |
| User-defined literals | `__cpp_user_defined_literals` | `200809L` |
| Variadic templates | `__cpp_variadic_templates` | `200704L` |

#### C++14 Features

| Feature | Macro | Value |
| ------- | ----- | ----- |
| Aggregate classes with default member initializers | `__cpp_aggregate_nsdmi` | `201304L` |
| Binary literals | `__cpp_binary_literals` | `201304L` |
| Relaxed `constexpr`, non-const `constexpr` methods | `__cpp_constexpr` | `201304L` |
| Return type deduction for normal functions | `__cpp_decltype_auto` | `201304L` |
| Generic lambda expressions | `__cpp_generic_lambdas` | `201304L` |
| Lambda init-capture | `__cpp_init_captures` | `201304L` |
| Return type deduction for normal functions | `__cpp_return_type_deduction` | `201304L` |
| Sized deallocation | `__cpp_sized_deallocation` | `201309L` |
| Variable templates | `__cpp_variable_templates` | `201304L` |

#### C++17 Features

| Feature | Macro | Value |
| ------- | ----- | ----- |
| Aggregate classes with base classes | `__cpp_aggregate_bases` | `201603L` |
| Dynamic memory allocation for over-aligned data | `__cpp_aligned_new` | `201606L` |
| Lambda capture of `*this` by value as `[=,*this]` | `__cpp_capture_star_this` | `201603L` |
| `constexpr` lambda | `__cpp_constexpr` | `201603L` |
| Template argument deduction for class templates | `__cpp_deduction_guides` | `201703L` |
| Attributes for enumerators | `__cpp_enumerator_attributes` | `201411L` |
| Guaranteed copy elision through simplified value categories | `__cpp_guaranteed_copy_elision` | `201606L` |
| Hexadecimal floating literals | `__cpp_hex_float` | `201603L` |
| `inline` variables | `__cpp_inline_variables` | `201606L` |
| Fold expressions | `__cpp_fold_expressions` | `201603L` |
| `constexpr if` | `__cpp_if_constexpr` | `201606L` |
| Attributes for namespaces | `__cpp_namespace_attributes` | `201411L` |
| Make exception specifications be part of the type system | `__cpp_noexcept_function_type` | `201510L` |
| Allow constant evaluation for all non-type template arguments | `__cpp_nontype_template_args` | `201411L` |
| Declaring non-type template parameters with `auto` | `__cpp_nontype_template_parameter_auto` | `201606L` |
| Range-based `for` loop with different begin/end types | `__cpp_range_based_for` | `201603L` |
| Single-argument `static_assert` | `__cpp_static_assert` | `201411L` |
| Structured bindings | `__cpp_structured_bindings` | `201606L` |
| Matching of `template template` arguments | `__cpp_template_template_args` | `201611L` |
| Pack expansions in `using` declarations | `__cpp_variadic_using` | `201611L` |

#### C++20 Features

| Feature | Macro | Value |
| ------- | ----- | ----- |
| Aggregate initialization in the form of direct initialization | `__cpp_aggregate_paren_init` | `201902L` |
| `char8_t` | `__cpp_char8_t` | `201811L` |
| Concepts | `__cpp_concepts` | `201907L` |
| Conditional trivial special member functions | `__cpp_concepts` | `202002L` |
| `explicit(bool)` | `__cpp_conditional_explicit` | `201806L` |
| Immediate functions | `__cpp_consteval` | `201811L` |
| Trivial default initialization and asm-declaration in `constexpr` functions | `__cpp_constexpr` | `201907L` |
| Changing the active member of a `union` in constant evaluation | `__cpp_constexpr` | `202002L` |
| Operations for dynamic storage duration in `constexpr` functions | `__cpp_constexpr_dynamic_alloc` | `201907L` |
| `constinit` | `__cpp_constinit` | `201907L` |
| CTAD for aggregates and aliases | `__cpp_deduction_guides` | `201907L` |
| Designated initializer | `__cpp_designated_initializers` | `201707L` |
| Explicit template parameter list for generic lambdas | `__cpp_generic_lambdas` | `201707L` |
| Coroutines (compiler support) | `__cpp_impl_coroutine` | `201902L` |
| Destroying `operator delete` (compiler support) | `__cpp_impl_destroying_delete` | `201806L` |
| Three-way comparison (compiler support) | `__cpp_impl_three_way_comparison` | `201907L` |
| Allow pack expansion in lambda init-capture | `__cpp_init_captures` | `201803L` |
| Modules | `__cpp_modules` | `201907L` |
| Class types and floating-point types in non-type template parameters | `__cpp_nontype_template_args` | `201911L` |
| `using enum` | `__cpp_using_enum` | `201907L` |

#### C++23 Features

| Feature | Macro | Value |
| ------- | ----- | ----- |
| Non-literal variables, labels, and `goto` statements in `constexpr` functions | `__cpp_constexpr` | `202110L` |
| Explicit object parameter | `__cpp_explicit_this_parameter` | `202110L` |
| `consteval if` | `__cpp_if_consteval` | `202106L` |
| Multidimensional subscript operator | `__cpp_multidimensional_subscript` | `202110L` |
| Literal suffixes for `size_t` and its signed version | `__cpp_size_t_suffix` | `202011L` |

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
