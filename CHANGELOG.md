# Changelog

All notable changes to the "pustota" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## 0.37.0

- Removed contrast theme
- Fixed `'str | None'` code highlight in Python
- Fixed exception classes definition highlight in Python

## 0.36.0 aka The First Public Release

- Added Lua support
- Added SQL support
- Added XML support
- Added PowerShell support
- Added Clojure support
- Fixed RST support
- Fixed `"$var"` highlight in Bash

## 0.35.0

- In Python fixed that some regex patterns where highlighted as keywords
- In TypeScript fixed `null` and `undefined` highlight in type annitations
- In TypeScript `this` and `object` in types, like `clone(): this`,
  are no longer highlighted as constants, same as `string` or `any`
- In JavaScript and TypeScript `constructor` is now highlighted
  as a method definition, not a keyword
- In TypeScript fixed `accessor` to be a keyword
- In TypeScript fixed `namespace` to be a keyword
- In JavaScript and TypeScript fixed `10n` to be a constant
- In JavaScript and TypeScript fixed `contructror` to be a function definition
- In JavaScript and TypeScript some properties like `Math.PI`
  are no longer highlighted as a constant
- In JavaScript and TypeScript type usages inside class bodies,
  like `x as Foo` or `satisfies Foo`, are no longer highlighted as types,
  JSDoc types like `{Foo}` inside classes are now comments
- TSX is now highlighted exactly like TypeScript: `enum`, `namespace`,
  `accessor`, `:` in type annotations, `null` and `undefined` in types,
  `10n`, and function-typed properties like `render: () => void`
- In JavaScript and TypeScript `const` names are no longer highlighted
  as function definitions, even when the value is an arrow function,
  like `const handleChange = () => {}`, this was already the case in TSX
- In Ruby fixed `4r`, `3i` and `1.5ri` to be constants
- In Ruby `@` and `@@` in variable names are no longer highlighted as keywords,
  they are plain text, same as `$`
- In Ruby fixed module name highlight
- In Ruby fixed method calls in endless methods without parentheses,
  like `def to_report = self.class.foo`, highlighted as function definitions
- In Ruby `|` around block parameters, like `{ |key, value| }`,
  are now highlighted as operators, same as Rust closures
- In Dart only class and extension type definition names
  are highlighted via semantic tokens, type usages like `String`
  or `int` are no longer highlighted
- In Haskell only type definition names in `data`, `newtype` and `class`
  are highlighted, type usages and `instance ToJSON Hash` are no longer
  highlighted as definitions
- In Elixir `defimpl` names are no longer highlighted as definitions,
  like `impl` in Rust, `defmodule` and `defprotocol` names still are
- In Elixir fixed `#{}` highlight in strings, now they are plain text
- In Rust `enum` names are now highlighted as type definitions,
  same as `struct` and `trait` names
- In PHP fixed `const`, `enum` and `trait` to be keywords
- In PHP types like `int|string|null` are no longer highlighted as keywords
- In PHP `enum` and `trait` names are now highlighted as type definitions,
  same as `class` and `interface` names
- In Go fixed `0b` and `0x` highlight as numbers, not keywords
- In Makefile fixed `$(TOP_LEVEL)` definitions to be plain text
- In Makefile fixed `:=` to be an operator
- In TOML fixed time and date to be constants
- Python builtin names used as function names (`def set`), C `typedef` names,
  and Go `struct` and `interface` names are now highlighted
  via grammar injections instead of semantic tokens,
  so they work without a language server (and with cpptools in C)
- In C `struct` and `union` definition names, like `struct student { ... }`,
  are now highlighted, usages like `struct student s;` are not
- In Dart function and method definition names are now highlighted
  via semantic tokens, calls are not highlighted

## 0.34.0

- Added `typedef` name highlight in C via semantic tokens
- Added `struct` and `interface` definition name highlight
  in Go via semantic tokens, other type definitions
  like `type Set []interface{}` are not highlighted
- Removed type alias name highlight in TypeScript,
  `type Matcher = {...}` is not highlighted
- In TypeScript `type Alias = String` is no longer highlighted as a class
- In TypeScript fixed highlight `prop: () => number = () => {}` as method
- In TypeScript fixed `class Test2 extends Module.Class {}` highlight,
  now `Module` is not highlighted
- In Ruby fixed `require` highlight, it is now a keyword
- In Ruby fixed `new` and `private` highlight, they are now keywords

## 0.33.0

- Added semantic highlight support
- Added `pustota contrast` theme, a brighter variant of `pustota`
- Fixed `type` keyword highlight in Python
- Fixed method highlight when method name matches builtin type name in Python

## 0.32.0

- Added `pustota light` theme, based on Ayu Light colors
- Theme files are now generated by `npm run build`
  from a shared layout (`src/theme.js`) and per-theme palettes (`src/palettes/`)

## 0.31.0

- Fixed `#[]` highlight in Rust, now only `#` is highlighted
  when ligatures are disabled

## 0.30.0

I screwed up the versioning policy in this release.
So, starting from `0.30.0` it would be beta releases.

- Fixed a bug in Rust with `<$` operator color

## 0.0.29

- Fixed invalid function usage highlights in C code

## 0.0.28

- Fixed invalid keywords highlight, #61

## 0.0.27

- Fixed `.new()` highlight in `ruby`, #57

## 0.0.26

- Fixed debug breakpoints colors

## 0.0.25

- Fixed inlay hints color, #40

## 0.0.24

- Fixed VSCodium support

## 0.0.23

- Added VSCodium support, #16

## 0.0.22

- Improve `C` highlight: fix `union` and `enum`, #32
- Improve `C#` highlight: fix types and classes highlight

## 0.0.21

- Improve `CSS` highlight: fix `@keyframes` highlight, #30

## 0.0.20

- Improve `TypeScript` highlight: `enum` is now highlighted properly, #27
- Improve `JavaScript` highlight:
  `extends Module.Class` is now highlighted properly, #26

## 0.0.19

- Improve `CSS` highlight: now less constants are highlighted
- Adds CSS test file

## 0.0.18

- Project was moved to https://github.com/pustota-theme org
- All links were updated

## 0.0.17

- Fixes Python highlight of types

## 0.0.16

- Fixes installation problem

## 0.0.15

- Fixes how functions deinitions with names
  like `__module__` or `set` are highlighted in Python

## 0.0.14

- Improve `C` highlight: do not colorize builtin types
- Imporve `go` highlight: highlight function names

## 0.0.13

- Revert `0.0.12` change

## 0.0.12

- Fixes Python builtins not highlighted when used as function names

## 0.0.11

- Fixes old legacy Python builtins not highlighted when used as function names

## 0.0.10

- Fixes `${}` highlight in JS / TS
- Fixes last char highlight when typing a string without ending quote in JS / TS

## 0.0.9

- Fixes `alias` keyword in Bash

## 0.0.8

- Added Lisp support

## 0.0.7

- Fixed `mod` highlight in Rust
- Fixed `->` in Python annotations highlight

## 0.0.6

- Fixed Markdown headings highlight
- Fixed keywords highligh in jsdoc, phpdoc, etc
- Fixed Makefile syntax highlights
- Fixed PHP syntax highlights
- Added configuration instructions
- Ignored multiple folders from the result build

## 0.0.5

- Fixed ternary operator in Ruby
- Fixed `.editorconfig` file colors
- Fixed INI and TOML colors
- Fixed escape chars in Python's strings
- Fixed Bash's function definitions

## 0.0.4

- Fix several Markdown syntax highlights
- Fixed theme name to be lowercase: `pustota`

## 0.0.3

- Fixes multiple JS and TS syntax highlights
- Removes "incorrect" scope matcher
- Enforce more `#0A0E14` usage

## 0.0.2

- Adds theme icon

## 0.0.1

- Initial release
