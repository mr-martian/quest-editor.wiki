The contributors to this project all have somewhat different opinions of text editors and different reasons for being involved. The following is our thoughts on what we hope to achieve.

Daniel (@mr-martian)
------

For me this starts with the thought that how computers process text is broken at most levels but that this is probably not impossible to fix:

### Fonts

Fonts are too constrained by the starting assumption that a sequence of discrete rectangles is a good representation of human writing. That does a decent job of displaying printed English, but you don't even have to leave the Latin alphabet before you start running into issues (for example, any diacritics that don't a pre-composed form in Unicode that the font creator included).

Once you start messing with something as basic as text rendering, it seems to me that making a new editor isn't necessarily all that much more work than fitting it into an old one, plus this gives an opportunity to fix other annoyances.

Of course, in the short run, we'll almost certainly want to support existing fonts for the sake of usability.

### Assorted Exciting Ideas

The following are things that seem really cool:

* Plugin system set up from the beginning to enable code from different places to communicate with more than just text streams
* Spellchecking on code
* Queuing several edits and then applying them to a whole file


d-us-vb (@d-us-vb)
------

My interest in this project is mostly about fixing the frustrating features of Emacs:
* Very steep learning curve
* Unpredictable "easy customization interface"
* Difficult to configure
* Elisp (Decent programming language, but difficult for beginners and not very resource efficient)
* Better font support (but admittedly, Emacs handles this better than a lot of editors)
* Single-threaded: One misbehaving extension can cause Emacs to crash. 

Some ideas for how to fix these problems:
* More intuitive defaults for whoever wants to learn it (options for MS-DOS vs. Emacs vs. Vim style standard shortcuts)
* Keyboard layout agnosticism if people want to use ergonomic vim bindings with Dvorak or something like that.
* Drastically improved GUI and mouse support (while maintaining 100% keyboard driven-ness), like following conventional GUI design principles.
* Better official tutorial and documentation geared towards beginners.
* Include by default a number of convenience features/plugins: something similar to Treemacs, Helm and which-key, while also including Dired and Org.
* Provide a better customization interface that behaves more intuitively
  * Font face priority more explicit, better warnings for conflicting styles
* Use an extension language with more procedural syntax.
* Easy access to the syntax highlighting markup AST (so you can see what the parser is actually doing, so you can set faces for Markdown and Org properly)
* Support for multithreading and multiprocessing.

Other (maybe) intriguing ideas:
* Arbitrarily nestable tab or window groups
* 1-to-1 command to GUI event correspondence.

<!-- TODO: the necessity of good parallelism, and tradeoffs between multiprocessing, multithreading, and user vs kernel threads for organizing program control, and ensuring a consistently smooth, no-typist-left-behind experience. -->

Bee (@killerbee13, aka Fish)
------

My primary interest in a new text editor is to provide an excellent editing experience, with simple and easy customization, usable by people with absolutely no programming experience, without compromising on extensibility and flexibility, and especially accessibility. I believe that with a robust core that provides a base level of functionality, the experience of using, configuring, and extending the editor can be made simple and expressive. _I apologize that this letter is so long; I lacked the time to write a shorter one. (I'll edit this down later.)_

### The things that annoy me about existing text editors and IDEs include:
* Poor ergonomics. Often, some or most keyboard shortcuts are hardcoded, some features may have no keyboard shortcuts at all, common operations may take several clicks and/or keystrokes to perform, and edge cases will be awkward to deal with.
* Poor accessibility and flexibility. Most developers develop software primarily for themselves. This fact is largely unavoidable, especially in open-source software. However, when a user comes along who wants (or needs) to use software in a way that is different from what the designer had in mind, this conflict is brought into focus, and different developers handle the situation with varying degrees of grace. Additionally, sometimes these issues can't be fixed by the application developer, because the underlying issue is with library code. This may go several levels deep. Many well-used libraries, such as native system GUI frameworks like GTK+, have over time acquired a large number of accessibility features. But this history often brings with it complexity and technical debt, or it may limit theming by making all applications look similar. Thus, many developers to turn to newer libraries, with simpler or more customizable designs, either not recognizing or not caring about the inherent trade-off they are making. Libraries like Electron have become popular because they allow every single aspect of the GUI to be styled however the designer wants, but this comes at the expense of consistency (it is becoming impossible to have consistent UI theming across disparate applications as more and more devs choose 'branding' instead) and accessibility, as their custom widgets don't interface with screen readers or other accessibility tools, or their custom themes have contrast or colorblindness issues. Full Unicode support, including for directional text or unusual characters, is also highly spotty. In Notepad++ for example, some text areas use a different font from the main editing area, which means that Unicode characters such as ů or ṙ to appear as boxes when typed into the search and replace menu, for instance.
* Idiosyncratic design. This overlaps with the above problems to an extent. Some editors force you to learn not only some new keybindings, but an entire new paradigm of human-computer interaction, such as Emacs. In Emacs, every single feature has a bespoke implementation that differs from comparable features in various ways. Sometimes, these differences are useful, such as the different undo system it uses, while others are just inconsistency for no reason of modern relevance, like the way that every single UI element or editing action in Emacs is named in a way that runs counter to the standard names used for literally every other kind of software. Instead of cutting and pasting text, you 'kill' and 'yank' it. Instead of 'frames', there are 'windows'. Instead of the backspace key, you type \<DEL> (not to be confused with \<Delete>). Instead of plugins, you have 'modes'. The list goes on. Emacs is not the only offender, but it is the most egregious.
* Wasteful design. Text is one of the smallest and lightest resources computers have to deal with, to the extent that entire novels take less memory than a single high-resolution photo. (The average book on Amazon Kindle, according to one website, is about 2.5 MiB. A single photo from my cell phone, even when stored with JPEG compression, typically takes 3-4 MiB.) However, many modern text editors use incredible amounts of memory, and often suffer from performance issues with large files. There is no good reason for a text editor to _ever_ struggle to keep up with a fast typist—even if that editor is running on a 15-year-old computer. It is an unfortunate fact of life, however, that almost all of us have encountered software that struggles to keep up even with fairly slow typists on high-end modern hardware, which execute upwards of 20,000,000 clock cycles per keystroke, as an extremely rough approximation.
* Poor adaptability to syntax. At minimum, every text editor should allow for setting custom indentation settings per language. Some languages like Make have a semantic distinction between tabs and spaces, while others, such as YAML, ban tabs outright. Additionally, many editors only support highlighting a limited set of languages, or have idiosyncratic or overly complex ways of specifying new highlight definitions, such as long XML files or making the user manually write a tokenizer in a scripting language.
* Configuration being either too limited and simplistic, or being far more complex than necessary.
  * Prime examples of the former include most basic text editors (Notepad, Featherpad, Leafpad, etc). In these editors, there are typically only a handful of settings in total, and many things are simply not configurable at all.
  * The latter extreme is exemplified first and foremost by Emacs, but to a lesser extent by editors such as VS Code and Atom. In Emacs, the only way to configure the editor at all is to write a configuration _script_ in Emacs Lisp. For most purposes, this is unnecessary complexity that worsens the experience of the user for no real gain. Emacs Lisp is a language unique to Emacs, and Lisp as a family of languages has become ever more obscure over time, such that most people will be encountering it for the first time. It also contributes to the common complaint that Emacs takes too long to start up.
    * Fundamentally, using a programming language to express configuration suffers from severe and unavoidable problems as a result of the halting problem. It is often desirable to write programs that adapt to and modify their own configurations, such as through a GUI, or simply for persistence of runtime-toggled modes; however, it is difficult (and in the general case, impossible) to write a program which takes as an input another program and modifies it optimally to change its output in a specific way. This is possible (and not even especially hard) if the input program is known to follow a trivial structure, and often programs can be written that will automatically generate from scratch such trivial scripts, but this is no counterargument at all, because if you know that all configuration scripts will be trivial, then the fact that they are scripts, and the fact that more complex programs are expressible at all is unnecessary complexity which is only begging to cause problems down the line. Therefore, using a configuration script is fundamentally at odds with providing an accessible and fully-featured configuration experience.
    * This argument suggests applying what I call "the principle of least power" to configuration and plugins. The principle of least power simply states that limiting the capabilities and the ways that parts of a program can interact with each other results in a simpler and more comprehensible overall design, and often can have benefits to performance as well.
  * In VS Code and Atom, as well as some other editors, most configuration is simple data, in a language such as JSON, which is manipulated by plugins written in a full programming language, like JavaScript. This structure works quite well in theory, however, the specific implementation chosen by these editors sacrifices accessibility and discoverability in the name of implementer laziness. Forcing end-users to modify structured data, especially in languages like JSON which are not designed with ergonomics as a primary consideration (JSON is one of extremely few text formats for _any purpose_ that does not have standard comment support, which I consider unacceptable for human interface use), still poses a worse experience for users. A GUI allows for users to easily discover what settings are available, what values are valid for each, and what their defaults are, using well-known design patterns going back decades. A user editing a text configuration file simply has to hope that the documentation is well-written or that someone else will have posted their question online already. We can do better.
  * This is not to say that the GUI should be the only way to access settings. Textual settings files have some clear advantages. However, using a GUI is _in no way_ incompatible with backing it up with a textual configuration system, and in fact many programs already do this, using (in order of ease of editing) INI files or ad-hoc settings.txt files; simple structured data languages like TOML or YAML; or less ergonomic languages like the aforementioned JSON or XML.
* Poor or non-standard support for important editing commands. These include regular expression-based search and replace, which vary widely between programs. The most common omission is multiline regex support. Also, some regex engines have pathological worst-case time complexity on some inputs, despite the fact that this is a well-known problem that can be easily avoided.

All of these problems are solvable, and in most cases solutions are well-known, but I haven't encountered any single editor which solves all of them at once. **Ideally, I want an editor which has IDE-level support for _every_ language, instead of just a few, while still being efficient and ergonomic.**

### Some miscellaneous ideas I've expressed about this project:
* "The plugin model should be written with the assumption that the end-user does not _need_ to learn the plugin language just in order to configure the editor."
* "I wanted to make simple things simple and to ensure that complex things are not impossible or unnecessarily hard."—Stroustrup
* "Dealing with large files is rare, but when you do it, you very quickly find all the faults in your editor's handling of them."
* As little code should be run on startup as possible. Plugins should ideally just load their initial state from the configuration files.
* Program state should be persistent by default, in order to prevent data loss due to crashes or other events. Non-persistence should be the exception, and justified accordingly.