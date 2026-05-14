# Changes in this fork compared with upstream [basis_universal](https://github.com/BinomialLLC/basis_universal/)

## CMakeLists.txt

## Fix warnings

This are only needed because KTX-Software includes basis_universal as a subrepo (submodule) and likes to build everything with `-Werror` set. The warnings were new in basis_universal v2.0.0. Prior versions needed no warning fixes.

## Fix `reuse lint`

## .gitignore tweaks
