# Glossary

This document contains words and definitions for terms as they are used in Quest and its documentation. Some terms may be synonymous in other domains.

Core -- similar in principle to the kernel of an operating system, Core implements the basic functionality one would expect of a text editor: any datastructures required, undo/redo information, keyboard and mouse event routing, and messaging between extensions. It also manages all threading, giving extensions computer time. We expect that using Quest with only core will feel similar to Nano.

Overlay -- An overlay is a type of plugin that changes the behavior or editing experience throughout the entire editor. Some overlays behave as a service that can be invoked, like org's org-capture, or potentially a screen reader.

Extension -- an editor extension is a component that gets compiled and statically linked to the editor. We don't expect most users to bother with non-official extension, as they should only be used when performance or logical coupling of different editor components makes sense to use more primitive mechanisms than what Core provides to plugins.

Plugin -- a plugin is a program (potentially much larger than Core itself) that attaches itself to Core and provides functionality to make the editor more powerful.




