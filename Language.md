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

Now that the initial definitions are out of the way, how about an example? The following code contains every syntactic structure in the language.

```
01 'example' => ex;
02
03 fib n => switch n {
04   0 => 0;
05   default => + (fib (- n 1)) (fib (- n 2));
06 };
07
08 main => (
09   fib 5 -> ex.print;
10   stream [5; 3; 8]
11     -> map (+ 2)
12     -> collect
13     -> ex.print
14   ;
15 );
```

There are a couple of things to note about this example. The first is that if you plug it into the library and try to run a function, it will crash. WDTE defaults to having almost no functions defined for it at all. This includes basic functions such as `+`, `print`, and others.

The second thing to note is the overall structure. A WDTE script is, at its core, a list of import statements and function declarations, in any order. In the above example, there is only one import statement, on line 1. An import statemnt begins with a string literal, which can be either single or double quoted, is followed by an assignment operator (`=>`), an identifier