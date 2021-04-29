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


