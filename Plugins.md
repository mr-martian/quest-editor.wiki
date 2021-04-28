An editor is only as powerful as its extensibility.

There are some plugins that we consider important enough to implement ourselves, and .... we will! These are all 1st party plugins. They are listed in this document. We hope that Quest's users will write (and share) their extensions. These are 3rd party plugins. Creating plugins requires some method of interfacing with the internals of the editor to control its functionality. Below is a list of loosely formed ideas about functionality that needs to be available.

# 1st Party Plugins
* Emacs Helm clone
* Auto-complete
* Which-key clone
* Hierarchical project explorer (like treemacs)
* Org clone
* Git porcelain
* Tab manager

# Interface
* Network support 
  * accessing files on a server
  * syncing across devices
  * collaborative editing
* Buffer Interaction
  * Arbitrary number of text entry points (cursors)
  * setting editable text boundaries
* Buffer Content Manipulation
  * Language Server Protocol support