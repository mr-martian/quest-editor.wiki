# Glossary

This document contains words and definitions for terms as they are used in Quest and its documentation. Some terms may be synonymous in other domains.

Core -- similar in principle to the kernel of an operating system, Core implements the basic functionality one would expect of a text editor: any datastructures required, undo/redo information, keyboard and mouse event routing, and messaging between extensions. It also manages all threading, giving extensions computer time. We expect that using Quest with only core will feel similar to Nano.

Overlay -- An overlay is a type of plugin that changes the behavior or editing experience throughout the entire editor. Some overlays behave as a service that can be invoked, like org's org-capture, or potentially a screen reader.

Extension -- an extension is a component written in the extension language that extends the capabilities of the editor. It uses Core's built-in messaging system to communicate with other extensions and plugins.

Plugin -- a plugin is a separate binary that uses sockets to communicate with core and other editor components, hence an LSP server or 
nimsuggest would be considered plugins.




