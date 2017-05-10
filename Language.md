WDTE is a dynamically-typed, functional-ish, lazily-evaluated scripting language.

<dl>
  <dt>Dynamically-Typed</dt>
  <dd>In WDTE, the type follows the value at runtime, rather than the variable at parse-time. There are only a few built-in types, strings, numbers, and arrays, but more can easily be added.</dd>

  <dt>Functional-ish</dt>
  <dd>WDTE takes some minor design inspiration from Haskell and Lisp, but drops the functional scheme where it's too annoying. WDTE was designed primarily as a scripting language, so emphasis on building good, functional abstractions is basically non-existent. If one wants, the language can be treated almost as if it's not functional at all.

  That being said, there are a few quirks along those lines which will be covered in greater detail below. In particular, every single value of any kind in the language is a function. Even the built-in types are functions.</dd>

  <dt>Lazily-Evaluated</dt>
  <dd>Functions in WDTE are comprised of recursive chains of unevaluated expressions. These expressions are only evaluated when the Go package's client explicitly calls them. This will be explained in detail below.</dd>
</dl>

WDTE only has a handful of types of literals:

<dl>
  <dt>Strings</dt>
  <dd>String literals can be either single or double quoted. In either case, several escape sequences are available, including `\n` and `\t` Literals may contain newline characters, which will be included by default. If the newline itself is escaped, it will not be included. Any other character, when escaped, is simply included in the string.</dd>

  <dt>Numbers</dt>
  <dd>Number literals may be any positive or negative floating point number. If the number is positive, it can *not* be preceded by a `+`. `3`, `-3`, `-3.5`, and `3.5` are all valid literals. `+3` is not.</dd>

  <dt>Arrays</dt>
  <dd>Array literals are semicolon seperated lists of expressions contained between square brackets. For example, `[3; 5]`. A semicolon before the closing square bracket is technically required by the grammar, but the scanner will insert it automatically if there isn't one there explicitly. In general, don't include the semicolon for single-line literals, but do include it for multiline literals.</dd>
</dl>

Along with the above literals, there are a number of keywords and symbols, as well as identifiers. Identifiers are differentiated from strings by not being surrounded by quotes. Other than that, they may contain any character that wouldn't cause an ambiguity with the keywords, symbols, or literals. For example, the aforementioned `+3` is a valid identifier. Don't use it though. That would be dumb. Identifiers are used for denoting functions, arguments, and imports.

Here's a list of all of the keywords, including symbols:

* `.`
* `->`
* `{`
* `}`
* `[`
* `]`
* `(`
* `)`
* `=>`
* `;`
* `switch`
* `default`


Now that the initial definitions are out of the way, how about an example? The following module contains every syntactic structure in the language.

```
01 'example' => ex;
02
03 fib n => switch n {
04   0 => 0;
05   default => + (fib (- n 1)) (fib (- n 2));
06 };
07
08 main => (
09   ex.print (fib 5);
10   stream [5; 3; 8]
11     -> map (+ 2)
12     -> collect
13     -> ex.print
14   ;
15 );
```

There are a couple of things to note about this example. The first is that if you plug it into the library and try to run a function, it will crash. WDTE defaults to having almost no functions defined for it at all. This includes basic functions such as `+`, `print`, and others. It also defaults to not knowing how to import modules.

The second thing to note is the overall structure. A WDTE script, or module, is, at its core, a semicolon-seperated list of import statements and function declarations, in any order. In the above example, there is only one import statement, on line 1. An import statemnt begins with a string literal, which can be either single or double quoted, is followed by an assignment operator (`=>`), and an identifier. When the script is parsed, the client can tell the library how it want to handle imports. For more information, see [the library overview][library-overview].

Now lets walk through the function definitions. Lines 3 through 6 contain a definition for a simple, recursive Fibonacci number calculator. A function declaration is an identifier followed by zero or more argument declarations, which are also identifiers, followed by the assignment operator, followed by an expression. An expression is a 'single', which will be explained in a second, followed by zero or more arguments, also singles, optionally followed by a 'chain'. A single is a type of simple expression. It's any expression which contains no arguments, essentially. In other words, it's a single function reference, a literal, a compound, or a switch.

Besides literals, function references are the simplest type of single. A function reference is an identifier optionally followed by a `.` and another idenentifier. If the second part is absent, the first identifier is assumed to refer to an argument to the current function or, if none match, then to another function declared elsewhere in the same module. If the second part is present, then the first is assumed to be a reference to an import, and the second is a function defined in the imported module. The first is a namespace, in other words. An important thing to note is that only functions declared in imported modules can be accessed from the current module, not modules imported by those other modules.

Switches are WDTE's only conditional expression. They also contain the only non-symbolic keywords in the language. A switch starts with the keyword `switch`, followed by an expression, followed by zero or more semicolon-seperated cases in squigly braces. A case is an expression, the assignment operator, and another expression. Cases are evaluated in the order that they appear. If any of them match the initial expression, then the right-hand side of that case is returned. In place of an expression on the left-hand side, the keyword `default` may be used. If a default case is encountered while checking cases, it is always returned. Once a case is returned, no more cases will be checked. Note that the last case must be followed by a semicolon, unlike with arrays.

[library-overview]: Library