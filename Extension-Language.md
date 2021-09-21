Quest will have a bespoke extension language, because we couldn't agree on any individual existing language and we thought we could improve on all of the options we considered. We have not quite settled on a name yet, but options include Hero(ine), Vellum, and Guffin. For the purposes of this draft, it will be called _Un-Named Extension Language_, or **UNEL** for short, because that is an awful name that will definitely get replaced, lest anyone thinks that it's from the 70s.

UNEL is to be a general-purpose high-level compiled language leveraging LLVM for high performance. UNEL is to be mostly procedural, not Object-Oriented, and will have elements borrowed from functional programming. Potentially, some language constructs will be defined in terms of a concatenative computational system. It will natively support linking to C++ and vice versa, so that extensions written in it will not be forced to use a C FFI API to communicate with Core (which will be written at least partially in C++). But unlike C++, UNEL is not a systems programming language: there is no plan to create a freestanding version nor is it intended for writing low-level hardware interfaces in. Nor is it meant to be a scripting language, like JavaScript or Python, which many programs use for their extensions. Instead, it is specialized to be an applications programming language.

### Some core design pillars for the design of UNEL are:
1. The design of the language must not artificially restrict any use-cases. If a programmer so desires, they should be able to write a program that has nothing to do with Quest at all in UNEL.
2. A language that makes you consider subtle issues is important if you want a maintainable project. Therefore, readability and long-term productivity have priority over short-term ease of writing short programs. Additionally, safety and clear semantics are more important than terse notation for bug-prone low-level operations, even if they are fairly common. However, balance and moderation is important; refer back to pillar #1.
3. Despite the above, it is impossible to design a language which eliminates the possibility of writing bad and unreadable code. For that reason, useful features like operator overloading must not be sacrificed because of what they *might* be used for. Therefore, the language should be extensible to create DSLs which are more suited to individual applications. In support of this, and borrowing a design goal from C++, user-defined types should have the same level of support as builtin types in the language.
4. The purpose of a static type system is to prove (a subset of) program correctness, *not* to bog the programmer down in pointless details. Typing should be automatic and user-friendly as much as possible, while still ensuring common bugs are impossible to make. With a well-designed static type system, "You never have to say what type something is, and you can change what type something is at runtime, just like for dynamic typing. You get duck typing and row polymorphism, just like dynamic typing. The only difference is that instead of a runtime type error when the duck typing fails, you get a compiler error, which also gives you more details."
5. The same 'Principle of Least Power' described for program configuration should be applied to the language as a whole. Features including pervasive immutability-by-default, encapsulation, access control, and enforceable class invariants are useful precisely because they restrict what is possible for any given piece of the program to do. Limiting power makes programs more comprehensible and predictable.
6. The macro/reflection system should not be a "shadow language", and should be capable of expressing any useful metaprogram. It should never be necessary to use an out-of-language code generator such as Yacc.
7. Type classes and type constraints [(Conor Hoekstra)](https://www.youtube.com/watch?v=iPVoCTgvi8M) both have unique advantages, as well as drawbacks. I believe that some advantages of type classes can be adapted to apply to type constraints as well, without bringing over their drawbacks as well. 
8. The language must natively support dynamic loading of modules in order to be an effective extension language, which is a rare feature in compiled languages (aside from in the context of derived class hierarchies, and not including ordinary dynamically-loaded libraries).
9. C defined a very poorly-behaved and confusing system for integer arithmetic, especially as regards unsigned types, which has formed a de facto standard despite how terrible it is. Implementing a new language allows us to take a different, better approach.

### Major features (will) include:
* Predominantly-inferred static typing
* Pattern matching, including implicit pattern matching and compound type unwrapping
* Strong support for immutability
* Well-developed compile-time reflection and generative metaprogramming facilities
* Hygienic macros
* Builtin support for RAII
* Uniform Function Call Syntax (UFCS)
* Pipeline operators
* Modules and namespaces
* First-class functions
* Opt-in mandatory tail call optimization
* Coroutines
* Error reporting with optional/result types, rather than exceptions
* Optional references replace nullable pointers

UNEL's syntax is not based on any individual language, but borrows ideas from C++, Rust, Zig, Nim, Haskell, Scala, and others. Variables and references are immutable by default and type annotations are almost all optional. Unlike most languages, but like Zig, UNEL templates use the same syntax as regular functions, instead of a separate "shadow syntax" with `<>` that artificially separates certain kinds of information, preventing interoperability. The operational semantics are currently defined in reference primarily to a procedural model, but functional and concatenative models have also been discussed. If it's not untenable, we may end up with a hybrid computational model. Erlang's process model may be a good model for how Core should handle extension threads. If we decide to do that, we will probably incorporate some features from Erlang into UNEL as well.

Bee has been keeping a "language sketch" in the form of hypothetical implementations of some basic applications in their idealized form of the language, which is located [here](https://github.com/mr-martian/quest-editor/blob/6368c2ec7504ee3e291196b748be7ff4a4a8e455/src/Language/containers.txt).