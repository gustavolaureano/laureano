---
title: "T.I.L.: Literals comparison in C thru pointer equality"
date: 2018-07-23T16:05:00+00:00
slug: "t-i-l-literals-comparison-in-c-thru-pointer-equality"
aliases:
  - /2018/07/23/t-i-l-literals-comparison-in-c-thru-pointer-equality/
tags: ["C", "Strings", "TIL", "Zephyr"]
comments: false
---

While analyzing the [Zephyr OS](https://www.zephyrproject.org/) source code I found the following routine:

<!-- Note: the original embedded code snippet was not present in the WordPress source -->

Which does device binding using the device's name (in string format) as parameter, and it's interesting because it first tries to find a match comparing the string's addresses, only in the case of no matching it does the classic `strcmp` approach as fallback.

This is clever because it assumes that if the two strings are literals (i.e. compile-time defined) the compiler will allocate it only one time in ROM (even if the string was defined multiple times in code) and the address comparison will be valid (although this behavior is not language defined and could not be optimized by the compiler, today this is standard in every major compiler like GCC).

Additional information and discussion:
- <https://stackoverflow.com/questions/11144118/c-compare-two-string-literals>
- <https://stackoverflow.com/questions/3289354/output-difference-in-gcc-and-turbo-c>
