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
