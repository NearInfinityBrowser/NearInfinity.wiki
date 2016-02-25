1. <a href="#open-file">Open File...</a>
1. <a href="#open-game">Open Game...</a>
1. <a href="#refresh-tree">Refresh Tree</a>
1. <a href="#release-dialog-tlk-lock">Release Dialog.tlk Lock</a>
1. <a href="#game-properties">Game Properties...</a>
1. <a href="#bookmarked-games">Bookmarked games</a>
  1. <a href="#add-current-game">Add current game...</a>
  1. <a href="#edit-bookmarks">Edit bookmarks...</a>
1. <a href="#recently-opened-games">Recently opened games</a>
1. <a href="#quit">Quit</a>


## Game Menu

<a name="open-file" />
#### Open File...

Use this option to open supported files that are not directly related to the current game. You can either choose from a file selection dialog or drag and drop the file from your file manager into the drop region.

You can also open internal game resources this way by selecting `Open internal file` and select the resource from the list.

**Shortcut:** `Ctrl+I` (Mac OS X: `Command+I`)


<a name="open-game" />
#### Open Game...

This option allows you to open a new game. The new game is determined by the file `chitin.key` which is part of every Infinity Engine game installation. Near Infinity remembers the last game and automatically opens it when you start this tool the next time. (**Note:** Game installations found in the same folder of the `NearInfinity.jar` always take priority.)

**Shortcut:** `Ctrl+O` (Mac OS X: `Command+O`)


<a name="refresh-tree" />
#### Refresh Tree

You can use this option to instruct Near Infinity to reset all temporary caches. It is mainly useful if you want Near Infinity to detect new resources added to the override folder(s) of the game.

**Shortcut:** `F5`


<a name="release-dialog-tlk-lock" />
#### Release Dialog.tlk Lock

With this option you can force Near Infinity to close the `Dialog.tlk` (and `DialogF.tlk` file if available) if it had been opened previously. Use it if you've made any changes to this file outside of Near Infinity and you want to make these changes visible.


<a name="game-properties" />
#### Game Properties...

This option displays a summary of relevant game properties. It includes the path(s), available languages, the location of the game's configuration file and an overview of supported resource types.


<a name="bookmarked-games" />
#### Bookmarked games

This submenu allows you to bookmark games with a user-defined name. It is mainly useful if you are a modder and have installed many differently configured game installations in parallel. 


<a name="add-current-game" />
##### Add current game...

This option will add the currently opened game to the bookmark list. You can specify a custom name for it. The name will also be displayed in the window title bar of Near Infinity if available.

**Shortcut:** `Alt+Ctrl+B` (Mac OS X: `Command+Option+B`)


<a name="edit-bookmarks" />
##### Edit bookmarks...

[![Bookmark Editor](../preview/ni-bookmark-editor.jpg "Bookmark Editor")](../images/ni-bookmark-editor.png)

Opens a simple bookmark editor. It allows you to remove bookmarked games, change their names or move their position in the bookmark list.


<a name="recently-opened-games" />
#### Recently opened games

This submenu stores a list of the most recently opened games for easy access.


<a name="quit" />
#### Quit

Closes Near Infinity.

**Shortcut:** `Ctrl+Q` (Mac OS X: `Command+Q`)
