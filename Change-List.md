# Changes in this fork compared with upstream [basis_universal](https://github.com/BinomialLLC/basis_universal/)

## CMakeLists.txt

See https://github.com/KhronosGroup/basis_universal/blob/a660e7be16d667a2569890430e630ce66d31ac59/CMakeLists.txt#L6-L38

## Fix compile issues

* #include \<exception\> for std::terminate in basisu_containers_impl.h. Recent clang versions won't compile this file without it.

* Fix summing of a cluster's colors in etc1_optimizer::init() in external/basis_universal/encoder/basisu_etc.cpp. Fixes https://github.com/BinomialLLC/basis_universal/issues/476.

## Fix warnings

Raised by c++20, GCC 15.2 and MSVC. These fixes are only needed because KTX-Software includes basis_universal as a subrepo (submodule) and likes to build everything with `-Werror` set. The warnings were new in basis_universal v2.0.0. Prior versions needed no warning fixes.

Fixing one warning from g++15.2 required a code change: swapping the calloc params in `external/basis_universal/encoder/basisu_opencl.cpp`. This is so the param specified as `sizeof(x)` is passed as the "size" param.

## Fix `reuse lint`

It fails due to a missing license file: BSD-3-Clause.txt for a license used in several source files. The license text file is now included.

The deprecated `.reuse/dep5` has been updated to `REUSE.toml`.

## .gitignore tweaks

These ignore the myriad files created in the source tree when running Binomial tests. They are intended to make the Git work area a more pleasant place to work.
