# Introduction

Vellum is best described as being a procedural language that feels very much
like a functional language. Like most modern languages, it is multi-paradigm, with
an intentional neglect of object-orientation. It blends elements from the

* procedural
* functional
* concatenative
* generic

programming paradigms to make (what we hope) a rich and productive programming
experience.

# Overview

## Structured syntax

## Substrate syntax

# Types

## Builtin types

These types are built into the language. All compound types are ultimately composed of some combination of builtin types.

### Integers

Like many languages, Vellum has two families of integer types: signed and unsigned. Each can be declared to have any bit width. The signed types are spelled `iN` or `int(N)` and the unsigned types are spelled `unsigned(N)` or `uN`, for any values of `N` between 1 and an implementation-defined limit of no less than 65,536 (2^16) and no greater than 2147483647 (2^31-1). (`i0` and `u0` are valid, but are aliases of `None` and are not integer types. Attempting to specify a width greater than 2147483647 is a syntax error.)

The `int(N)` and `unsigned(N)` types are, in fact, builtin templated `struct`s defined in the compiler. This means that they fit in very naturally with the rest of Vellum's type system.

Additionally, the type `iSize` is defined to be an alias to the signed integer type with the width of a pointer on the machine. (There is no complementary `uSize`, as it is not generally needed in Vellum, but there is a type `abi::size_t` provided by the library, intended for interfacing with C and C++. Several other ABI-compatibility integer types are also defined in the library. For more details, see the ABI/FFI section.)

Integer types are also used to represent string code units, often ambiguously called "characters". Encoding is specified externally. For ABI compatibility with C, the type `abi::wchar_t` is defined as an alias to an implementation-defined integer type. The types `abi::char`, `abi::char8_t`, `abi::char16_t`, and `abi::char32_t` are also defined as aliases to the obvious corresponding integer types.

### Floating-point Numbers

Vellum has two binary floating-point types, `Float32` and `Float64`. These are defined to be IEEE754 single and double precision, respectively, and generally correspond to C's `float` and `double`, respectively. (There is also `abi::long_double`, which is an implementation-defined type compatible with the C `long double` type on the platform.)

Unlike the integer types, the floating-point types are not part of a larger generalized family. There is an underlying template for the purposes of genericity, but its argument is an `enum`, defined as follows:

```
enum vll::Float_Tag {
    single,
    double,
    long_double,
    // implementation-defined
}

struct Float(f : vll::Float_Tag);
```

### `Bool`

The `Bool` type is in fact a builtin `enum` type, exactly equivalent to:

```
enum(u1) Bool #[exhaustive, castable] {
    false = 0,
    true = 1,
}

let const false = Bool::false;
let const true  = Bool::true;
```

Except that `Bool`, `true`, and `false` are all keywords and thus this code would not be valid Vellum. (Note however that despite having a literal following the `::`, which is normally invalid syntax, `Bool::true` is a valid construct which is identical to the literal `true`.)

That is, `Bool` is an enumeration of two values which is explicitly convertible to and implicitly convertible from an underlying one-bit unsigned integer type and, in fact, any other integer type as well.

### Byte

The type `Byte` is the type of raw memory. 

### References and pointers

Vellum has 3 reference type categories, which are spelled `&T` (reference to `T`), `&mut T` (mutable reference to `T`), and `&const T` (reference to immutable `T`). Both `&mut T` and `&const T` can be implicitly converted to `&T`, but the reverse conversions are impossible. Additionally, an lvalue of type `T` can be implicitly converted to `&T` (or `&const T` if valid) in certain situations, such as function calls, but not to `&mut T`. The unary prefix `&` operator may be used on an lvalue of type `T` to obtain a `&mut T`.

Vellum also distinguishes between references to scalar (non-array) types (`&T`), array types of fixed bound (`&[N]T`), and array types of unknown or dynamic bound (`&[*]T`), as well as (for multidimensional arrays) combinations of the latter two. For scalar references, the unary postfix `^` operator may be used on any kind of reference to obtain an lvalue of the same mutability. The `.` operator may implicitly dereference a scalar pointer when looking up the name to bind. No other operations are defined.

For array references, the postfix `[]` operator can be used to index the referenced array and yield an lvalue referring to an element thereof. Additionally, pointer arithmetic may be performed on array references. No other operations are defined. The `.` operator may be used on array references when the called function acts on the reference itself, but not when the called function acts on the element type. That is, `pa.f` will never call `pa[0].f`.

Vellum does not have null references. Any reference is guaranteed to refer to an object of the specified type. Additionally, dynamic array references keep track of the size of the referenced array. A regular reference may refer to a mutable object and may alias with either mutable or immutable references (but never both). Immutable references cannot refer to mutable objects and cannot alias with mutable references. This lack of aliasing allows for certain optimizations to be made. If nullable reference semantics are desired, use an optional reference instead. This specific case is optimized to avoid storing a discriminator in the union, instead using the underlying null pointer as a discriminating value.

For compatibility with unsafe languages such as C, raw pointer types are also defined. These may be qualified as mutable or immutable in the same way as for references. Note that `*const T` (as opposed to `*mut T` and `*T`) has no direct equivalent in C or C++ and therefore cannot be used with those languages' ABIs.

References may be converted to the corresponding raw pointer type. For references to arrays of unknown bound, this strips the size. For references to arrays of known bound, two conversions exist, one preserving the bound and one dropping it (thus, `&[N]T` is convertible to both `*[N]T` and `*T`). A raw pointer may be null. Raw pointers can be dereferenced with either the `^` or `[]` operators. Thus, `*T` acts somewhat like an unchecked `(?&T)|(?&[]T)`.

A raw pointer may be pattern-matched on to eliminate null; the other branch may be a non-optional reference of compatible mutability (not to an array of unknown bound, however, because the dynamic size information cannot be re-introduced).

### Optional and Result

Denoted by the `?` type constructor (as in `?T`), the optional type is in fact a language-level alias for the union type `T | None`. However, several builtin operators are defined for this specific union configuration.

The Result type, denoted by the `!` type constructor, is an alias for `T | Fail`.

### Owner and Shared

The primary means for managing dynamic memory is with the `owner(T)` and `shared(T)` smart pointers. `owner(T)` models unique ownership and may not be copied, only moved. `shared(T)` models shared ownership via reference counting, and therefore allows copying. Generally it is uncommon to need explicit heap allocations, and when you do need them, `owner(T)` is typically used at least an order of magnitude more often than `shared(T)` is. Unlike references, smart pointers may be null.

The declaration
```
let mut x : owner(T) = f();
```
declares `x` as a mutable owner of an immutable object. That is, `x` may be mutated (such as to release the owned object and obtain a new one) but the owned object cannot be. In contrast,
```
let y : owner(mut T) = f();
```
declares `y` as an immutable owner of a mutable object. That is, the `T` instance may be mutated, but `y` will always own exactly that object until its destruction.

### `None`

The `None` type and singleton is a builtin alias of the empty tuple `()`. It serves as the primary Unit type for Vellum, though it is possible to define others using `struct`s. It is used to represent empty values and expressions with no meaningful result. It is also used as the replacement for `void` return types in C.

Because there is only one value of type `None`, the token `None` refers to both the value and the type of that value.

In type theory, the Unit type is the analogue of the number 1, and acts as a "multiplicative constant" in that a product type (tuple) gains no extra values by including it. That is, `(T, None)` is compatible in both directions with `(T)`.

### `Noreturn`

`Noreturn` is the Bottom type in Vellum. It is a type with no values, aliasing the empty `union`. It is impossible to instantiate a value of type `Noreturn` and is used as a signal that an expression does not return a result to its caller. It is the type of flow control operators like `result` and `end`, which jump to a different part of the program, as well as functions such as `abort`, which end execution of the program. As an empty union, `Noreturn` is a supertype of (is conformable with in expressions) all other types, and cannot itself be a union alternative. 

In type theory, the Bottom type is the analogue of the number 0, and acts as an "additive constant", in that a sum type (union) gains no extra values by including it. That is, `T | Noreturn` is compatible in both directions with (and is in fact definitionally identical to) `T`.

### `Type`

`Type` is a builtin alias for a union type with alternatives for `struct`s, `enum`s, `tuple`s, `union`s, arrays, references, pointers, and functions. It is used for reflection and metaprogramming, and is most commonly used as a parameter type for templates. Values of type `Type` may be constructed at runtime, but no mutable operations can be performed on them; they are merely tokens which can be inspected to get such properties as the name of a type.

### `__intN` and `__uintN`

The `__intN` and `__uintN` type families are used as the lowest-level implementation types of integers within the compiler (for instance, `__int32` is the type of the argument to the `int(N)` template). There is almost no reason to use them directly, as they are less featured than the regular `int(N)` and `unsigned(N)` types. The full list of low-level integer types is exactly: `__int8`, `__int16`, `__int32`, `__int64`, `__uint8`, `__uint16`, `__uint32`, and `__uint64`. Each such type is an independent type; they are not instantiations of templates. No other bit widths of low-level integers are defined.

## Enums

An `enum` is a type with enumerated, named values. They are similar to scoped `enum`s in C++, but by default the conversion to integer type is one-way only. Several attributes are provided to extend the basic functionality. 

The builtin `Bool` type is in fact just an `enum` type with two values. The only special properties it has are that its enumerators, `true` and `false`, are also keywords, and certain unique builtin operators are defined for it.

`enum` types may be templated.

## Tuples

Tuples, also known as product types in type theory, are the most basic way to aggregate multiple values together into a single object. A tuple is comprised of an ordered, fixed-size, heterogenously-typed sequence of anonymous subobjects. Tuples are implicitly created and unwrapped by the language in many contexts. Because the members are anonymous, a tuple type is exactly identified by its list of members. A tuple of tuples is conformable with a tuple formed from the concatenation of all of its member tuples. A tuple of a single element is conformable with that element's bare type. 

The `None` type is in fact an alias for the empty tuple. Tuples may contain the `None` type, but it may be implicitly dropped or introduced by conversions, given that concatenation with an empty tuple is the identity function.

The primary tuple type constructor is the parenthesized comma-separated list. In contexts where commas and parentheses have special meaning, tuple types may also be constructed with the named `tuple(Ts...)` type constructor. The empty tuple may be written as `()`, but `None` is generally the preferred spelling.

## Unions

Unions, also known as variants or as sum types in type theory, are used when a value may be of exactly one of several possible alternative types. Union alternatives are unordered and duplicates are ignored, which is to say that a union type is comprised of a set, rather than a list, of types.

The `Noreturn` type is in fact an alias for the empty union. 

The primary union type constructor is `|`. When in generic variadic contexts, where binary operators are less ergonomic to write, the named `union(Ts...)` type constructor may also be used. 

## Functions/closures

Functions and closure types are categorized along several axes. The most obvious one is the type signature, which is a combination of a tuple of argument types and a return type (which may be, but doesn't have to be, a tuple), separated by `->`. Every such combination is a unique function type signature. The normal tuple conformability rules do not apply to function arguments or return types; however, function type signatures that differ only in the insertion or removal of `None` are still conformable.

Aside from the infinite set of type signatures, function types are divided by purity and by captures. A pure function type is denoted by the `fn` keyword, while an impure function type is denoted by the `proc` keyword. References to pure functions can be converted to references to impure functions. Functions may capture either a simple reference, which is denoted by the `&` character before the argument list, or they may capture an arbitrary tuple of values, which are enclosed in braces before the argument list. A reference to non-capturing function can be converted to a reference to reference-capturing function.

Language linkage is part of the type of a function, and whether function types of different language linkage are convertible is implementation-defined.

No other conversions amongst function types are valid.

Function types are written as (described via a form resembling a regex) `(fn|proc) (&|{Cs...})? (As...) -> R`, where `As...` represents the arguments, `R` represents the return type, and `Cs` represents the value captures, if any. A reference to a function type is written by placing the `&` before the `fn` or `proc` keyword. Function types may need to be parenthesized in order to include them in unions.

## Arrays

Arrays are built into Vellum's type system. Both fixed-size and dynamic array types are provided, and multidimensional types may have any combination of bounds. Dynamic bounds are indicated by the lack of a number in the type-id. A fixed-size linear array is spelled `[N]T`, while a dynamically-sized linear array is spelled `[]T`. A square array of size 10×10 is spelled `[10, 10]T`, while a 2D array whose size is unknown in both dimensions is spelled `[,]T`. Arrays of constant size are allocated on the stack by default, while arrays of dynamic bound are allocated automatically on the heap. This allocation is managed via RAII.

## Structures

The most powerful way to define a new type in Vellum is the `struct`. 

### `This`

Within the body of a `struct`, the type `This` refers to that struct. This allows for a more uniform and less noisy declaration syntax.

# Declarations

## Variables

## Functions and closures

The basic unit of behavior in Vellum, as in all procedural languages, is the function/procedure. Vellum maintains a distinction in the type system between pure and impure functions. Pure functions are introduced by the `fn` keyword, while impure functions, or 'procedures' in Vellum parlance, are introduced with the `proc` keyword. Pure functions are free of side-effects and are referentially transparent, which means that they are very easy to reason about. Additionally, pure functions can be executed at compile-time, which enables very powerful and seamless metaprogramming. However, aside from the most trivial programs, at some point, some manner of stateful interaction with the environment must be performed for the program to do its job. Thus, procedures exist.


### Signatures

A function signature represents its type.

``` 
fn(InType) -> OutType 
```

```
proc(InType) -> OutType 
```

It is relatively uncommon in Vellum to have to fully specify the types of all arguments to a function or procedure. Most functions, rather, are generic. This may sound problematic if you are familiar with most other statically typed programming languages, because generic functions are more difficult to write. However, in Vellum, the most common way to be generic is to simply write the simplest code that works. Type annotations are generally extra details in Vellum, usually not critical to understanding programs.

### Linkage



Functions and procedures have language linkage. This is denoted by `extern` plus any string constant. This is used for linking to code written in other languages. If unspecified, the default language linkage is `extern "Vellum"`. `extern "C"` and `extern "C++"` are the most likely other values. 

### ABI

Vellum is a native language, and like all native languages, provides the ability to call or be called by programs written in any other native language. However, native interfaces are dominated by—nay, defined by—C and its particular strengths and weaknesses. Thus, no matter what is natural in any other language, they must support the data representations and the level of abstraction provided by C. Vellum is no different. The industry-standard way that C interoperability is achieved is ABI compatibility. Vellum additionally aims to target C++ ABI compatibility, in order to more efficiently communicate higher-level concepts such as ownership semantics. However, C++ is a much more complex target.

For this purpose, Vellum provides a number of ABI-compatibility features. Other than language linkage, most of these are in the forms of type definitions in the `std::abi` namespace. Using these types, function signatures can be written that are compatible between languages.

### Statements

Vellum is an expression-oriented language, which means that statements are a very minor part of the syntax. In fact, the only kinds of statements that are not also expressions are variable declarations and assignments.

## Templates

Various constructs besides functions can also be parametrized; the mechanism Vellum provides for this is templates. `struct`, `enum`, and `trait` declarations can all be templated.

## Traits

## Concatenative Macros

## Reflection

# Expressions

## Primary expressions

### Literals

## Flow control

All control flow in Vellum is done with expressions, rather than statements. This is unusual for a procedural, structured language, but it is the standard for concatenative languages.


## Compound expressions

### Arithmetic operators

| operator | arity | position | meaning                 |
|----------|-------|----------|-------------------------|
| `+`      | 2     | infix    | addition                |
| `+?`     | 2     | infix    | checked addition        |
| `+%`     | 2     | infix    | wrapping addition       |
| `+`      | 1     | prefix   | unary plus*             |
| `-`      | 2     | infix    | subtraction             |
| `-%`     | 2     | infix    | wrapping subtraction    |
| `-?`     | 2     | infix    | checked subtraction     |
| `-`      | 1     | prefix   | negation                |
| `*`      | 2     | infix    | multiplication          |
| `/`      | 2     | infix    | division                |
| `%`      | 2     | infix    | remainder               |
| `mod`    | 2     | infix    | modulus                 |

* The unary plus operator is defined in the core language, for numeric operands, to return its operand unchanged. It exists for consistency with unary minus, better known as negation. 

### Bitwise operators

| operator | arity | position | meaning              |
|----------|-------|----------|----------------------|
| `&`      | 2     | infix    | bitwise AND          |
| `\|`     | 2     | infix    | bitwise OR           |
| `xor`    | 2     | infix    | bitwise exclusive OR |
| `~`      | 1     | prefix   | bitwise complement   |
| `<<`     | 2     | infix    | left shift           |
| `>>`     | 2     | infix    | right shift          |

### Logical operators

| operator | arity | position | meaning              |
|----------|-------|----------|----------------------|
| `and`    | 2     | infix    | logical AND          |
| `or`     | 2     | infix    | logical OR           |
| `not`    | 1     | prefix   | logical complement   |

The logical AND and OR operators short-circuit, as in most languages.

### Relational Operators

| operator | arity | position | meaning                  | Overloadable |
|----------|-------|----------|--------------------------|--------------|
| `==`     | 2     | infix    | equal to                 | Yes          |
| `!=`     | 2     | infix    | not equal to             | No           |
| `<=>`    | 3     | infix    | 3-way comparison*        | Yes          |
| `<`      | 2     | infix    | less than                | No           |
| `>`      | 2     | infix    | greater than             | No           |
| `<=`     | 2     | infix    | less than or equal to    | No           |
| `>=`     | 2     | infix    | greater than or equal to | No           |

* Also known as the spaceship operator. It is used as a basis for the more usual comparison operators.

### Assignment Operators

| operator | arity | position | meaning           |
|----------|-------|----------|-------------------|
| `=`      | 2     | infix    | initialization*   |
| `:=`     | 2     | infix    | assignment*       |
| `+=`     | 2     | infix    | increase          |
| `+?=`    | 2     | infix    | checked increase  |
| `+%=`    | 2     | infix    | wrapping increase |
| `-=`     | 2     | infix    | decrease          |
| `-?=`    | 2     | infix    | checked decrease  |
| `-%=`    | 2     | infix    | wrapping decrease |
| `*=`     | 2     | infix    | multiply          |
| `/=`     | 2     | infix    | divide            |
| `%=`     | 2     | infix    | remainder         |

* Technically, the `=` and `:=` tokens are not operators, but rather syntactic elements. They cannot be used within expressions, but only in their dedicated syntactic constructs.

### Conditional operators

| operator | arity | position | meaning           |
|----------|-------|----------|-------------------|
| `? :`    | 3     | infix    | conditional       |
| `?:`     | 2     | infix    | orelse*           |
| `??`     | 2     | infix    | recovery**        |

* Also known as the 'elvis' operator, binary `?:` returns its left operand if it evaluates to true, or else its right operand.
** Similar to the "null-coalescing" operator found in many dynamic/GC languages, the `??` operator acts as a type-level conditional operator. If the left operand's type is a failure type, it evaluates and returns its right operand. Otherwise, it returns its left operand.

### Other operators

| Operator | arity | position | meaning                    |
|----------|-------|----------|----------------------------|
| `&`      | 1     | prefix   | address-of                 |
| `.`      | 2     | postfix  | member access              |
| `^`      | 1     | postfix  | dereference*               |
| `[]`     | 2+    | postfix  | element access             |

Contrasting with C's prefix `*`, the Vellum dereference operator `^` is postfix, such that all pointer-consuming operators are uniformly on the right. Also contrasting with C, the `.` operator will automatically* dereference pointers, rendering the C `->` operator redundant.

* Due to UFCS, the `.` operator may find a function taking a pointer as an argument and thus it will not dereference the argument. This is usually the desired behavior anyway, but in rare instances it may be necessary to write `p^.x`, which is *actually* the direct equivalent to `->` in C. The lack of need for parentheses make a dedicated operator for this case unhelpful.

### Special Operators

| Operator | arity | position | meaning                    |
|----------|-------|----------|----------------------------|
| `(:`     | 1     | prefix   | begin substrate expression |
| `:)`     | 1     | postfix  | end substrate expression   |
| `::`     | 2     | infix    | scope resolution           |
| `\|>`     | 2     | infix    | pipeline rewrite           |
| `#`      | 1     | prefix   | reflection                 |
| `@`      | 1     | prefix   | injection                  |
| `consume` | 1    | prefix   | destructive move           |
| `drop`   | 1     | prefix   | end lifetime               |

The sequence `(: ... :)` is an abbreviation of, and exactly identical in meaning to, the sequence `substrate { ... }`.

# Functions and Procedures

Vellum supports several mechanisms by which an object can participate in the
environment.

  * Functions, which may not have side effects.
  * Procedures, which may have side effects.
  * Overloaded data structures (not finalized)
  
Vellum has two syntaxes for handling callable functions and procedures:

* Structured Syntax
* Concatenative Syntax

## A Primer for Concatenative Programming

The concatenative substrate of Vellum is what makes it somewhat unique, as concatenative programming is largely overlooked, but nonetheless quite powerful. It is a useful statement to say it is the dual of Lisp, in that rather than everything being a list that may be reduced, in concatenative expressions, everything is a function composed of other functions. 

Others have noted that concatenative programming is like an amplifier: bad or naive programmers produce unreadable write-once code, whereas good programmers can write brilliant, crystal clear programs. For this reason, this section is entitled _Here be Dragons_. Concatenative syntax is seductive and easy to misuse and as such, we include a synaptic guide to avoid misunderstandings and avoidable mistakes.

## Tenets of Concatenative Programming

### Words and Vocabularies

Concatenative programming languages borrow much terminology from Forth, the first concatenative language, most notably, the terms _word_ and _vocabulary_. A word is analogous to a function, and a vocabulary is analogous to a namespace. Forth didn't have explicit namespaces, using only the global namespace, but modern languages like Factor and Kitten do. The distinction between words and functions is at least somewhat useful because as will be explained later, functions in applicative languages are not equivalent to words in concatenative languages. We will hence borrow this terminology. Keep in mind that for all intents and purposes, a function is a word, but a word is not necessarily a function.

### Point Free Style

Point Free programming is a style in which named variables are not used. Instead, data is passed from one function to another function, note necessarily given an identifier, like a variable. This is similar to the Unix pipeline, in which a program often provides text data to stdout, and the `|` operator can pipe it in to the next program without the original data needing to be explicitly named, such as in the example of `find . | grep "snakes and dogs"`.

Named variables are useful whenever a single invariant value appears multiple times in an expression, such as in mathematical formulas. It obfuscates the intent to use stack shuffling (described below) to avoid binding a name to a value to compute such things, and defining words for each value pollutes the environment. and so there are mechanisms to create scoped variable names. In general, however, concatenative expressions should not be used in such situations directly, as the infix notation of the main language is more than adequate for expressing those operations.

### Stack Shuffling

Functions in most procedural languages make use of a stack to store temporary local variables. In concatenative programming, this is more true than ever (although the _vocobulary_ is another story, analogous to the heap). Concatenative programming requires _stack shuffling_ for the lowest level of abstraction. The operations in plain english are

* duplicate (the top item)
* swap (the top two items)
* rotate (the top three items i.e. item 3->1, 1->2, 2->3)
* drop (the top item)
* over (duplicate the second item, put it on top)

These words are the interface between the low level, literal machine operations, and the high level, (hopefully) crystal clear abstractions. It is common for mid-level words to use these to get data from the environment, but it is usually discouraged as they more often than not impair the readability and reasonability of the code.

### Everything is a function

Some languages, like Forth, take this to an absurd extreme, allowing this as valid:

`: 5 4 ;`

Which redefines `5` as a word that puts `4` onto the stack. This is not a valuable feature in any language outside of experimental or esoteric programming or code obfuscators (whose value is questionable to begin with), and hence most modern concatenative languages do not allow this. Nonetheless, it highlights the notion that all expressions in a concatenative language, even literals, behave exactly like regular functions that consume no data and return themselves.

### The Concatenative Monoid

A monoid in functional programming is a group with an identity value and a set that is closed under all operations. There must also be at least one operation that is commutative and associative, and every operation like this must have a corresponding inverse operation.

Concatenative programming takes the concept of a monoid to another extreme because all functions accept the working environment as an argument and return the new working environment as a result. This is referred to as _Stack Polymorphism_ in stack based languages. Vellum's model includes a stack in much the same way that procedural languages use stack allocation, but it also takes advantage of registers where possible.

### Quotations

Quotations are one of several methods for metaprogramming in Vellum (others including reflection, AST transformation, and templates). They can be thought of as anonymous words and create a higher level of indirection. Higher order functions (functions that accept functions as arguments) in applicative languages are analogous to words that accept quotations. Quotations, however, provide more power than lambdas or anonymous functions because they also allow for the creation of concatenative macros, i.e. transforming one or more simple functions into a more complex function at compile time.

### Concatenative Best Practices

* Definitions should be no longer than 10 words in the vast majority of cases, and have very descriptive names.
* Definitions should always have a clear environment effect. Many concatenative languages are stack based and hence refer to this as the _stack effect_. Vellum uses a different model for better conceptual compatibility with the main applicative language and hence refers to this as the environment effect
* Quotations should not contain large sub-expressions, but preferably one or two clearly named words or literals.
* Avoid stack shuffling in mid-level abstraction words. One of the powers of Vellum is that you can blend applicative code with concatenative code. Feel free to create functions to let the compiler handle stack shuffling for you so you can focus (and let those reading your code focus) on the intent.

While this may be obvious, concatenative programming is not a silver bullet. It _can_ make expressing some solutions easier or more clearly, but this usually requires a great deal of care to do well. The benefit is programs that are easier to read, but there is always the risk of writing incomprehensible code.

### Further Reading

Will add more resources later.

## Structured Syntax

## Concatenative Syntax



### Signatures

TBD

# Modules

