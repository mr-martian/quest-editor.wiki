# Introduction

Vellum is best described as being a procedural language that feels very much
like a functional language. Like most modern languages, is multi-paradigm, with
an intentional neglect object-orientation. It blends elements from the

* procedural
* functional
* metaprogramming 
* concatenative

programming paradigms to make (what we hope) a rich and featureful programming
experience.

# Syntax

## Structured

## Concatenative

# Metaprogramming

Metaprogramming is extremely powerful, and Vellum takes it quite seriously,
providing several mechanisms for implementing it.

## Static Reflection

## Templates

## Concatenative Macros

# Types

## Structures

## Enums

## Traits

# Operators

## arirthmetic operators

| operator | arity | position | meaning                 |
|----------|-------|----------|-------------------------|
| +        | 2     | infix    | addition                |
| +?       | 2     | infix    | conditional addition    |
| +%       | 2     | infix    | wrapping addition       |
| +        | 1     | prefix   | position*               |
| -        | 2     | infix    | subtraction             |
| -%       | 2     | infox    | wrapping subtraction    |
| -?       | 2     | infix    | conditional subtraction |
| -        | 1     | prefix   | negation                |
| *        | 2     | infix    | multiplication          |
| /        | 2     | infix    | division                |
| %        | 2     | infix    | remainder               |
| mod      | 2     | infix    | modulus                 |

* Typically will not be used on primitive types, but may be useful in overloading. Also, this word in this context is used to mirror "negation".


## logical operators

| operator | arity | position | meaning              |
|----------|-------|----------|----------------------|
| and      | 2     | infix    | logiacl and          |
| or       | 2     | infix    | logical or           |
| xor      | 2     | infix    | logical exclusive or |
| not      | 1     | prefix   | logical complement   |

## Bitwise operators

| operator | arity | position | meaning              |
|----------|-------|----------|----------------------|
| &        | 2     | infix    | bitwise and          |
| \|       | 2     | infix    | bitwise or           |
| ^        | 2     | infix    | bitwise exclusive or |
| ~        | 1     | prefix   | bitwise complement   |

## Relational Operators
| operator | arity | position | meaning                  |
|----------|-------|----------|--------------------------|
| ==       | 2     | infix    | equal to                 |
| !=       | 2     | infix    | not equal to             |
| <=>      | 3     | infix    | 3-way comparison*        |
| <        | 2     | infix    | less than                |
| >        | 2     | infix    | greater than             |
| <=       | 2     | infix    | less than or equal to    |
| >=       | 2     | infix    | greater than or equal to |

* Usually only defined as an overloaded operator.


## Assignment Operators

| operator | arity | position | meaning        |
|----------|-------|----------|----------------|
| :=      | 2     | infix    | assignment     |
| =        | 2     | infix    | initialization |

## Special Operators

| Operator | arity | position | meaning                        |
|----------|-------|----------|--------------------------------|
| (:       | 1     | prefix   | begin concatenative expression |
| :)       | 1     | postfix  | end concatenative expression   |

# Verbs

Vellum supports a number of name-bound objects capable of producing a value or
producing side-effects:

  * Functions, which may not have side effects.
  * Procedures, which may have side effects.
  * Overloaded data structures
  
Vellum uses two paradigms for handling callable functions and procedures:

* Structured Syntax
* Concatenative Syntax

## Regular Syntax

### Signatures
A function signature represents its type and it is necessary when assigning a
function pointer or passing one into another function.
``` 
fn(argument1: InType) -> OutType 
```
```
proc(argument1: InType) -> OutType 
```

# Modules



