# Overview

AgentScript (__AS__ for short) is a __dynamically typed__, __compiled__ language. It is (or rather _masquerades_ as) a general purpose language with extensions for the [Agent Game](TODOLINK). AS compiles to java code, and thus largely follows its semantics.

# Data types

The built-in primitives are:
- __number__: (64-bit floating point precision number, equivalent to java __doubles__). Number literals use `.` as the decimal separator.
- __boolean__: equivalent to java __booleans__. Literals are `true` and `false`.
- __string__: equivalent to java __Strings__. The literals are characters enclosed by `'`. with `\` as the escape character. Examples:
  ```
  'cake'
  'cat\'dog\n'
  ```
- __nil__: equivalent to java __null__

The language provides no mechanism to define custom data types; instead, general, heterogeneous data structures (__vectors__, __maps__ and __sets__) are provided via namespaces (`std.vector`, `std.map`, `std.set` respectively).

# Symbols

The identifiers which name things within the language are called __symbols__. Symbols comprise of two parts: a __namespace__ and a __name__, with at least one of the two specified. The __namespace__ part is a dot-separated list of _words_ (strings which match `[a-zA-Z_][a-zA-Z_0-9]*`). The __name__ part is a single word. If both are specified, then they are joined by `::`.

A __namespace symbol__ is a symbol with only a namespace part. It is used to name namespaces and import aliases. Examples: `foo`, `foo.bar` (multi-segment namespace names are preferred).

A __name symbol__ is a symbol with only a name part. It is used to reference local variables / constants / functions. Examples: `x`, `some_function_name`.

A __namespaced symbol__ is a symbol with both parts. It is used to reference constants / functions from foreign namespaces. Examples: `foo.bar::baz`.

# Namespaces

AS code is organized into __namespaces__, which are containers of __constants__ and __functions__. Each namespace is defined in its separate file. Namespace names must match their path relative to their respective root source path: if the root source path is `/src`, and the path to the file is `/src/foo/bar.as`, then the namespace name must be `foo.bar`.

Namespaces start with a namespace declaration, which is defined as:

```
'namespace' <name: namespace symbol>
```

Example:

```
namespace agent.core
```

This is followed by any number of __imports__, which are defined as:

```
'import' <name: namespace symbol> ('as' <alias: namespace symbol>)?
```

Example:

```
import std.core as core
import std.vector
```

Foreign constants and functions can only be used if their respective namespaces are imported, in which case both the full name and the alias can be used as the namespace part. Circular dependencies between namespaces is forbidden.

The import statements are followed by any number of __constant__ or __function__ definitions.

# Constants

__Constants__ are top-level, unmodifiable (read: non-rebindable) values. Constant definitions are defined as:

```
'constant' <name: name symbol> '=' <value: expression>
```

Examples:

```
constant X = 10
constant Y = 'cake'
constant Z = X + x()
```

# Functions

__Functions__ are top-level subroutines. Functions definitions are defined as:

```
'function' <name: name symbol> '(' <argName: name symbol>? (',' <argName: name symbol>)* ')'
  <statement>*
'end'
```

Example:

```
function increase(x)
  return x + 1
end
```

If a function has a __return statement__, then all reachable paths must end with a return statement. Functions without an explicit return statement implicitly return `nil` (therefore, all functions have return values).

# Metadata

__Metadata__ is custom data associated to certain elements (constants and functions for now). Metadata declarations must precede constant / function definitions. and are defined as:

```
'#[' <metaName: name symbol>? (',' <metaName: name symbol>)* ']'
```

Examples:

```
#[cake]
constant x = 10

#[cat, dog]
function do()
end
```

Known metadata includes:
- `private`: accessible only from within the current namespace
- `native`: enables the use of __native__ expressions and statements (see below)

# Variables and scope

Variables within functions (local variables) are defined as such:

```
<name: name symbol> '=' <expression>
```

There is no separate variable declaration / definition. The usual lexical scoping rules apply, as in java.

# Control flow

There are 2 special constructs for control flow: `if` and `while`, both follow the semantics of their java equivalents.

The syntax of `if` statements:

```
'if' <expression>
  <statement>*
('else if' <expression>
   <statement>*)*
('else'
   <statement>*)?
'end'
```

The syntax of `while` statements:

```
'while' <expression>
  <statement>*
'end'
```

# Comments

Single line comments with `//`, as in java.

# Statements

TODO

# Expressions

TODO

# Native expressions and statements

Constants / functions with `native` metadata may use native expressions or statements, which are valid java expressions enclosed by `"`, with the escape character `\` and the unquoting characters `{` and `}`.

Examples:
```
function cake(x, y, z)
  "System.out.println({x} + {y + z})"
end
```