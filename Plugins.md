An editor is only as powerful as its extensibility.

There are some plugins that we consider important enough to implement ourselves, and .... we will! These are all 1st party plugins. They are listed in this document. We hope that Quest's users will write (and share) their extensions. These are 3rd party plugins. Creating plugins requires some method of interfacing with the internals of the editor to control its functionality. Below is a list of loosely formed ideas about functionality that needs to be available.

# 1st Party Plugins
* Emacs Helm clone
* Auto-complete
  * I would like this to either be able to plug in to an LSP or just use context clues to deduce variable names within the file.
  * Perhaps a system to insert skeletons of commonly used structures in a language (loops, statements, functions, maybe even the main function)?
* Which-key clone
* Hierarchical project explorer (like treemacs)
* Org clone
* Git porcelain
* Tab manager
* Build system integration
* Terminal integration
* "Run sed expression/shell script on buffer"
* Effective large file editing
  * Editing operations previewed on screen before committing
  * Possibility to queue up multiple actions
* Elastic tabstops
* Intelligent/adaptive spellcheck using identifier declarations and word splitting
* Linter/formatter integration
* Flexible highlighting engine
  * Hierarchical, per-language token classes (i.e. String -> {SingleQuoteString, DoubleQuoteString}) for ease of theming
  * Something comparable to Notepad++ UDLs, or at least allowing highlighting from an EBNF-like input
  * Themable identifier-hash-based coloring and rainbow brace highlighting
* Format-aware hex editor
  * Decode/destructure known formats
  * Syntax highlighting/phantom brace insertion
* Code folding
* Advanced editing commands
  * Case conversion
  * Line operations
  * Whitespace/blank line operations
    * Remove unnecessary whitespace (language-aware)
  * Toggle block/line comments

# Core Functionality/Plugin Interface
* Settings database
  * Built-in persistence with optional per-setting volatility
  * Key-value based and backed by text files (TOML?)
  * Can be used for inter-plugin communication with configuration-changed event hooks
  * For consistency in speed of accessing settings, perhaps a tree-based map instead of a hash map?
    * Using a B Tree or one of its variants would even allow us to cache some settings on disk and still have somewhat consistent performacne.
* Network support 
  * accessing files on a server
  * syncing across devices
  * collaborative editing
* Buffer Interaction
  * Arbitrary number of text entry points (cursors)
  * setting editable text boundaries
  * Use of a persistent rope or other such data structure as first-class data type for buffer access
  * Piping/creating a temp file for external command
* Large file support
  * Only part of the file loaded in
  * Streaming used for full-file access
* Buffer Content Manipulation
  * Language Server Protocol support
  * Debugger support
