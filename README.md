# Kaleidoscope Language Specification

## 1. Language model

Kaleidoscope is a tiny procedural, expression-oriented language. It has functions, extern declarations, conditionals, loops, user-defined unary/binary operators, assignment, and local variables. All values have one type: **64-bit floating-point `double`**, so there are no user-written type annotations. ([LLVM][2])

Every function returns a `double`. Every expression produces a `double`.

---

## 2. Lexical structure

### Whitespace

Whitespace separates tokens but has no semantic meaning.

### Comments

```text
# this is a comment
```

A comment starts with `#` and continues until newline, carriage return, or EOF. ([LLVM][3])

### Identifiers

```ebnf
identifier ::= letter { letter | digit }
letter     ::= "A"…"Z" | "a"…"z"
digit      ::= "0"…"9"
```

Examples:

```text
fib
x
arg1
foo123
```

Underscores are **not** part of the tutorial lexer’s identifier rule.

### Keywords

```text
def
extern
if
then
else
for
in
binary
unary
var
```

These are recognized as special tokens rather than normal identifiers. ([LLVM][3])

### Numbers

```ebnf
number ::= { digit | "." }+
```

Examples:

```text
1
1.0
.5
42.25
```

The tutorial lexer accepts a loose pattern like `[0-9.]+` and converts it with `strtod`, so it is intentionally not a production-quality numeric lexer. ([LLVM][3])

### Operators and punctuation

Any otherwise unrecognized single ASCII character is returned as a character token. This is how operators like `+`, `-`, `*`, `<`, `=`, `:`, `!`, `|`, and `&` are represented. ([LLVM][3])

---

## 3. Top-level syntax

```ebnf
program        ::= { top_item }

top_item       ::= definition
                 | external
                 | expression
                 | ";"

definition     ::= "def" prototype expression

external       ::= "extern" prototype

top_expr       ::= expression
```

At the REPL/top level, semicolons are ignored as standalone separators. They are useful to tell the parser that a top-level expression is finished. ([LLVM][4])

Examples:

```text
extern sin(x);
extern cos(x);

def average(x y)
  (x + y) * 0.5;

average(10, 20);
```

Important quirk: **function prototypes use space-separated argument names, not commas**:

```text
def foo(x y z) x + y + z;
```

Function calls, however, use commas:

```text
foo(1, 2, 3)
```

---

## 4. Prototypes

```ebnf
prototype      ::= normal_prototype
                 | unary_prototype
                 | binary_prototype

normal_prototype ::= identifier "(" { identifier } ")"

unary_prototype  ::= "unary" operator "(" identifier ")"

binary_prototype ::= "binary" operator [ precedence ] "(" identifier identifier ")"

precedence       ::= number
operator         ::= single ASCII operator character
```

Examples:

```text
def foo(x y) x + y;

def unary!(v)
  if v then 0 else 1;

def binary> 10 (lhs rhs)
  rhs < lhs;
```

User-defined unary operators must take exactly **one** operand. User-defined binary operators must take exactly **two** operands. Binary precedence is optional; if omitted, the tutorial parser defaults it to `30`. If specified, precedence must be in the range `1..100`. ([LLVM][5])

Internally, user-defined operator functions are named like:

```text
unary!
binary>
binary:
```

---

## 5. Expressions

```ebnf
expression     ::= unary { binary_operator unary }

unary          ::= primary
                 | unary_operator unary

primary        ::= identifier_expr
                 | number
                 | "(" expression ")"
                 | if_expr
                 | for_expr
                 | var_expr

identifier_expr ::= identifier
                  | identifier "(" [ expression { "," expression } ] ")"
```

This means an identifier can be either a variable reference or a function call, depending on whether it is followed by `(`. Function call arguments are comma-separated. ([LLVM][4])

Parentheses group expressions but do not create AST nodes of their own.

---

## 6. Built-in operators

The final chapter-7 dialect installs these built-in binary operators:

| Operator | Precedence | Meaning                 |
| -------- | ---------: | ----------------------- |
| `=`      |          2 | assignment              |
| `<`      |         10 | less-than comparison    |
| `+`      |         20 | floating addition       |
| `-`      |         20 | floating subtraction    |
| `*`      |         40 | floating multiplication |

The tutorial says precedence `1` is the lowest. ([LLVM][6])

All binary operators are parsed left-associatively at the same precedence level.

### Comparison

```text
x < y
```

Returns `1.0` if true, `0.0` if false. The tutorial code lowers `<` to a floating comparison and converts the boolean result back to `double`. ([LLVM][5])

### Assignment

```ebnf
assignment ::= identifier "=" expression
```

Assignment is parsed as a binary operator, but code generation treats it specially. The left-hand side must be a variable name; `(x + 1) = 4` is invalid. Assignment stores the right-hand value and returns that value. Parenthesized chained assignment such as `x = (y = z)` is valid. ([LLVM][6])

In the final chapter-7 language, `=` should be treated as reserved for assignment, not as a normal user-defined operator.

---

## 7. User-defined operators

### Unary operators

```text
def unary-(x)
  0 - x;

def unary!(x)
  if x then 0 else 1;
```

Unary operators are prefix operators:

```text
-x
!!x
```

Unary operators bind tighter than binary operators. They are parsed recursively, so `!!x` means `!(!x)`. ([LLVM][5])

### Binary operators

```text
def binary: 1 (x y) y;
def binary> 10 (x y) y < x;
```

A binary operator definition gives the operator a precedence and function body. User-defined binary operators evaluate both operands; they do **not** short-circuit. The tutorial explicitly notes this for logical-looking operators such as `|`. ([LLVM][5])

Example sequencing operator:

```text
def binary: 1 (x y) y;

printd(1) :
printd(2) :
printd(3)
```

Because `:` returns its RHS, it behaves like a simple sequencing combinator.

---

## 8. Conditionals

```ebnf
if_expr ::= "if" expression "then" expression "else" expression
```

Example:

```text
def abs(x)
  if x < 0 then
    -x
  else
    x;
```

The condition is truthy if it is **not equal to `0.0`**. The result of the whole `if` expression is the value of the chosen branch. LLVM lowers this using basic blocks and a PHI node to merge the `then` and `else` values. ([LLVM][7])

There is no `elseif` keyword, but nested `else if` works because `else` expects an expression:

```text
if x < 0 then
  -1
else if x < 10 then
  0
else
  1
```

---

## 9. For loops

```ebnf
for_expr ::= "for" identifier "=" expression "," expression [ "," expression ] "in" expression
```

Shape:

```text
for i = start, condition, step in
  body
```

The `step` expression is optional. If omitted, the step is `1.0`. ([LLVM][7])

Example:

```text
for i = 1, i < n, 1 in
  putchard(42)
```

Semantics, approximately:

```text
i = start
loop:
  body
  condition_value = condition
  i = i + step
  if condition_value != 0.0:
    goto loop
  else:
    exit
result = 0.0
```

The loop condition is converted to boolean by comparing it with `0.0`, and the `for` expression always returns `0.0`. ([LLVM][6])

The loop variable is scoped to the loop body and shadows any outer variable of the same name. In the mutable-variable version, the loop variable can itself be assigned to inside the body. ([LLVM][6])

---

## 10. Local variables: `var/in`

```ebnf
var_expr ::= "var" identifier [ "=" expression ]
             { "," identifier [ "=" expression ] }
             "in" expression
```

Examples:

```text
var x = 1 in
  x + 2

var a = 1, b = 2, c in
  a + b + c
```

A `var` expression introduces one or more local variables. Each variable may have an initializer. If no initializer is given, it defaults to `0.0`. The body expression is evaluated with those variables in scope, and the value of the body is the value of the whole `var` expression. ([LLVM][6])

Initializer scope rule:

```text
var a = 1 in
  var a = a in
    a
```

The inner initializer sees the **outer** `a`, because the new variable is not added to scope until after its initializer is evaluated. ([LLVM][6])

---

## 11. Functions

```ebnf
definition ::= "def" prototype expression
external   ::= "extern" prototype
```

A function body is exactly one expression:

```text
def square(x)
  x * x;
```

There are no statements in the core language. Things that look statement-like are expressions: `if`, `for`, assignment, and `var/in`.

Function overloading is not specified. Since all arguments and return values are `double`, a function’s effective type is determined by its name and argument count. ([LLVM][4])

---

## 12. External functions

```text
extern sin(x);
extern cos(x);
extern printd(x);
extern putchard(x);
```

`extern` declares a function prototype with no body. This allows calls into externally provided functions and supports forward declarations. ([LLVM][4])

---

## 13. Informal complete grammar

```ebnf
program          ::= { top_item }

top_item         ::= definition
                   | external
                   | expression
                   | ";"

definition       ::= "def" prototype expression
external         ::= "extern" prototype

prototype        ::= identifier "(" { identifier } ")"
                   | "unary" operator "(" identifier ")"
                   | "binary" operator [ precedence ] "(" identifier identifier ")"

precedence       ::= number

expression       ::= unary { binary_operator unary }

unary            ::= primary
                   | unary_operator unary

primary          ::= identifier_expr
                   | number
                   | "(" expression ")"
                   | if_expr
                   | for_expr
                   | var_expr

identifier_expr  ::= identifier
                   | identifier "(" [ expression { "," expression } ] ")"

if_expr          ::= "if" expression "then" expression "else" expression

for_expr         ::= "for" identifier "=" expression "," expression
                     [ "," expression ] "in" expression

var_expr         ::= "var" identifier [ "=" expression ]
                     { "," identifier [ "=" expression ] }
                     "in" expression

identifier       ::= letter { letter | digit }
number           ::= { digit | "." }+
operator         ::= single ASCII operator character
```

---

## 14. Major non-features

Kaleidoscope does **not** have:

```text
strings
integers as a distinct type
booleans as a distinct type
arrays
structs
classes
modules
imports
return statements
statement blocks
while loops
break / continue
comments other than #
static type annotations
user-defined data types
```

The language is deliberately tiny because its purpose is to teach frontend construction with LLVM, not to be a complete production language.

[1]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html "My First Language Frontend with LLVM Tutorial — LLVM 23.0.0git documentation"
[2]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl01.html "1. Kaleidoscope: Kaleidoscope Introduction and the Lexer — LLVM 23.0.0git documentation"
[3]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl08.html "8. Kaleidoscope: Compiling to Object Code — LLVM 23.0.0git documentation"
[4]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl02.html "2. Kaleidoscope: Implementing a Parser and AST — LLVM 23.0.0git documentation"
[5]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl06.html "6. Kaleidoscope: Extending the Language: User-defined Operators — LLVM 23.0.0git documentation"
[6]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl07.html "7. Kaleidoscope: Extending the Language: Mutable Variables — LLVM 23.0.0git documentation"
[7]: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/LangImpl05.html "5. Kaleidoscope: Extending the Language: Control Flow — LLVM 23.0.0git documentation"
