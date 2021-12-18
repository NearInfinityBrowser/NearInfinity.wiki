1. [Backup on save](#backup-on-save)
1. [Allow launching games](#allow-launching-games)
1. [Ignore Override](#ignore-override)
1. [Ignore read errors](#ignore-read-errors)
1. [Show unknown resource types](#show-unknown-resource-types)
1. [Show table columns](#show-table-columns)
1. [Show search names in resource tree](#show-search-names-in-resource-tree)
1. [Show overridden files in bold in resource tree](#show-overridden-files-in-bold-in-resource-tree)
1. [Autocheck for Overrides](#autocheck-for-overrides)
1. [Keep view after copy operation](#keep-view-after-copy-operation)
1. [Show Strrefs in View tabs](#show-strrefs-in-view-tabs)
1. [Show colored structures in Edit tabs](#show-colored-structures-in-edit-tabs)
1. [Show colored blocks in Raw tabs](#show-colored-blocks-in-raw-tabs)
1. [Script Compiler](#script-compiler)
1. [Text Editor](#text-editor)
1. [Dialog Tree Viewer](#dialog-tree-viewer)
1. [Show ResourceRefs As](#show-resourcerefs-as)
1. [Show Override Files](#show-override-files)
1. [Default Structure Display](#default-structure-display)
1. [Change Global Font Size](#change-global-font-size)
1. [Look and Feel](#look-and-feel)
1. [Text Font](#text-font)
1. [TLK Charset](#tlk-charset)
1. [TLK Language (EE only)](#tlk-language-ee-only)


## Options Menu

#### <a name="backup-on-save"></a> Backup on save

Enabling this option instructs Near Infinity to make a backup of a resource whenever you save any modifications. Backups can be restored either by right-clicking on a resource in the navigation bar and selecting "Restore backup" from the context menu or by selecting a resource in the navigation bar and choosing [`Restore backup`](Documentation-File#restore-backup) from the `File` menu.


#### <a name="allow-launching-games"></a> Allow launching games

Enabling this option allows you to launch the game directly from Near Infinity. The game executable is determined based on the detected game. Custom executables can be defined by using [bookmarks](Documentation-Game#bookmarked-games).

![Launch Game button](images/ni-launch-game-button.png "Launch Game button")  
*The "Launch Game" button can be found at the top of the resource selection panel.*

![Launch Game popup](images/ni-launch-game-popup.png "Launch Game popup")  
*A popup menu shows up if more than one potential game executables are available.*


#### <a name="ignore-override"></a> Ignore Override

This option instructs Near Infinity to ignore any files found in the override folder(s) of the game. It can be used to inspect resources in their original state.


#### <a name="ignore-read-errors"></a> Ignore read errors

Enable this option to prevent displaying error message dialogs when you attempt to open corrupted or unreadable resources. Error message will be displayed in the status bar instead.


#### <a name="show-unknown-resource-types"></a> Show unknown resource types

Enable this option if you want to see resources with invalid filenames or resource types that are not supported by the current game or not (yet) recognized by Near Infinity at all.


#### <a name="show-table-columns"></a> Show table columns

This section allows you to customize the table view of structured resources.

- **Show field offsets:** This option adds a third column to structured resources in the "Edit" tab which displays the absolute offsets for each data field.
- **Show relative field offsets:** This option adds relative offsets to the offset column. It is only available for substructures. Requires the option `Show field offsets` to be enabled.
- **Show field sizes:** This option adds a fourth column to structured resources in the "Edit" tab which displays the size of fields and substructures in bytes.
- **Field size as hex number:** If this option is enabled then field size values are displayed in hexadecimal notation. Requires the option `Show field sizes` to be enabled.


#### <a name="show-search-names-in-resource-tree"></a> Show search names in resource tree

Enable this option to show search names in addition of resource names in the resource tree for selected resource types. Search names for `CRE`, `ITM`, `SPL` and `STO` resources are available for all games. Search names for `ARE` resources are available for Planescape Torment as well as Enhanced Edition games since patch 2.0. Other games will show search names only for selected `ARE` resources.


#### <a name="show-overridden-files-in-bold-in-resource-tree"></a> Show overridden files in bold in resource tree

This option will show game resources in the resource tree in bold when they are present in the override folder. It is mostly useful in conjunction with [`Show Override Files`](#show-override-files) set to `In ??? Folders (CRE, SPL, ...)` or `Split Between ??? and Override Folders`.


#### <a name="autocheck-for-overrides"></a> Autocheck for Overrides

This option instructs Near Infinity to check whether resources have been overridden each time a resource has been requested. If this option has been disabled then Near Infinity will only check for the existence of overridden resources after [opening a new game](Documentation-Game#open-game) or [refreshing the resource tree](Documentation-Game#refresh-tree).


#### <a name="keep-view-after-copy-operation"></a> Keep view after copy operation

By default the `Add copy of` operation on a resource will automatically select the newly created file. Enable this option to keep the original file selected.


#### <a name="show-strrefs-in-view-tabs"></a> Show Strrefs in View tabs

If this option is enabled you can see the string reference numbers for each string in game resources.


#### <a name="show-colored-structures-in-edit-tabs"></a> Show colored structures in Edit tabs

Enable this option to colorize substructures as well as their associated offset and count fields in structured resources.


#### <a name="show-colored-blocks-in-raw-tabs"></a> Show colored blocks in Raw tabs

With this option you can control whether data structures are colored in Raw tabs of structured resources.


#### <a name="script-compiler"></a> Script Compiler

- **Autocheck BCS:** Enabling this option instructs Near Infinity to automatically check each opened BCS resource for errors.
- **Show more compiler warnings:** With this option enabled the script compiler will generate an additional set of less severe warning messages.
- **Autogenerate BCS comments:** Enable this option to show helpful comments containing creature/item/spell names or resolved string references.


#### <a name="text-editor"></a> Text Editor

- **Tab Settings**
  - **Emulate Tabs with Spaces** determines whether tabs are converted into a number of spaces instead.
  - **Expand by 2/4/8 spaces** defines the size of a single tab in number of spaces. If you have enabled `Emulate Tabs with Spaces` the tab will be converted into that number of spaces automatically.
- **BCS and BAF**
  - **BCS Indent** defines how to indent lines of code in BAF, BCS or BS resources.
  - **Color Scheme** allows you to choose a syntax highlighting scheme of your choice.
  - **Enable Syntax Highlighting** enables or disables syntax highlighting for BAF, BCS or BS resources.
  - **Enable Code Folding** enables or disables the code folding feature for BAF, BCS or BS resources. With this feature you can hide or unhide blocks of code for better readability.
  - **Enable Automatic Indentation** determines whether decompiled BCS or BS resources are automatically indented for better readability.
- **Misc. Resource Types**
  - **Color Scheme for GLSL** allows you to choose a syntax highlighting scheme of your choice for GLSL files which are only available in Enhanced Edition games.
  - **Color Scheme for LUA** allows you to choose a syntax highlighting scheme of your choice for LUA files which are only available in Enhanced Edition games.
  - **Color Scheme for SQL** allows you to choose a syntax highlighting scheme of your choice for SQL files which are only available in Enhanced Edition games.
  - **Color Scheme for text strings** allows you to choose a simple syntax highlighting scheme of your choice for text strings from the dialog.tlk.
  - **Color Scheme for WeiDU log** allows you to choose a simple syntax highlighting scheme of your choice for the WeiDU.log.
  - **Enable Syntax Highlighting for GLSL** enables or disables syntax highlighting for GLSL resources.
  - **Enable Syntax Highlighting for LUA** enables or disables syntax highlighting for LUA resources.
  - **Enable Syntax Highlighting for SQL** enables or disables syntax highlighting for SQL resources.
  - **Enable Syntax Highlighting for text strings** enables or disables syntax highlighting for text strings from the dialog.tlk.
  - **Enable Syntax Highlighting WeiDU.log** enables or disables syntax highlighting for the WeiDU.log.
  - **Enable Code Folding for GLSL** enables or disables the code folding feature for GLSL resources. With this feature you can hide or unhide blocks of code for better readability.
- **Show Spaces and Tabs** displays special symbols to identify spaces and tabs in the text editor.
- **Show End of Line** displays special symbols for line breaks.
- **Show Highlighted Current Line:** If enabled text resources display a different background color for the line containing the text cursor.
- **Show Line Numbers** displays line numbers on the left margin of the opened text file if enabled.


#### <a name="dialog-tree-viewer"></a> Dialog Tree Viewer

- **Show icons:** Enable to show a symbolic icon in front of each state or response node to quickly tell them apart.
- **Sort states by weight:** Enable to sort root states in the same order as they are processed by the game engine. Otherwise, they are ordered by their appearance in the DLG resource.
- **Always show State 0:** Enable to always show the State 0 entry as a starting state in the tree. May be useful for debugging purposes.
- **Show colored entries from other dialogs:** Enable to colorize entries from external DLG resources.
- **Break cycles (NWN like tree):** Enable to breaks duplicate state/response cycles. They will instead link to the first available cycle. Prevents infinite recursion in the dialog tree.
- **Use different color for responses (PC replies):** Enable to colorize response nodes.
- **Show state/response numbers:** Enable to show state and response numbers in front of the respective nodes. Enabling this option is strongly recommended.


#### <a name="show-resourcerefs-as"></a> Show ResourceRefs As

Controls how resource names that contain a search name as well (such as `CRE`, `ITM` or `SPL` resources) are listed in resource reference lists.

**Available formats:** `Filename`, `Filename (Name)` and `Name (Filename)`.


#### <a name="show-override-files"></a> Show Override Files

Controls how to filter resources in the navigation bar that can be found in the override folder(s) of the game.

**Available formats:**
- `In ??? Folders (CRE, SPL, ...)`: All resources of supported types are put into their respective type folders (`CRE`, `SPL`, ...).
- `In Override Folder`: All resources are put into the `Override` folder in the navigation bar regardless of type.
- `Split Between ??? and Override Folders`: Only new resources are put into the `Override` folder of the navigation bar. Game resources which have been overridden are placed into their respective type folders (`CRE`, `SPL`, ...).


#### <a name="default-structure-display"></a> Default Structure Display

Controls which tab is displayed by default when you open a structured resource (such as `ARE`, `CRE`, `ITM` or `SPL`).

Available options: `View` and `Edit`.


#### <a name="change-global-font-size"></a> Change Global Font Size

Allows you to scale all text in Near Infinity. This option is mainly intended as a work-around for the inability of UI controls to scale depending on DPI settings of the display. It is recommended to use settings identical or close to the display scaling settings of your operating system. You may have to restart Near Infinity for the changes to take effect.


#### <a name="look-and-feel"></a> Look and Feel

Allows you to choose how to render the graphical user interface (GUI) of Near Infinity. By default Near Infinity uses the native Java GUI (`Metal`). However, you can choose between several more types, which usually contains one or more native-looking GUI schemes as well (depending on your operating system).

**Examples:**

[![Look and Feel: Metal](preview/gui-scheme-metal.jpg "Look and Feel: Metal")](images/gui-scheme-metal.png)  
*Look & Feel: Metal*

[![Look and Feel: Nimbus](preview/gui-scheme-nimbus.jpg "Look and Feel: Nimbus")](images/gui-scheme-nimbus.png)  
*Look & Feel: Nimbus*

[![Look and Feel: CDE/Motif](preview/gui-scheme-motif.jpg "Look and Feel: CDE/Motif")](images/gui-scheme-motif.png)  
*Look & Feel: CDE/Motif*

[![Look and Feel: Windows](preview/gui-scheme-native-windows.jpg "Look and Feel: Windows")](images/gui-scheme-native-windows.png)  
*Look & Feel: Native (Windows)*

[![Look and Feel: Mac OS X](preview/gui-scheme-native-osx.jpg "Look and Feel: Mac OS X")](images/gui-scheme-native-osx.png)  
*Look & Feel: Native (Mac OS X)*


#### <a name="text-font"></a> Text Font

Lets you choose the text font for structured or textual resources. You can either choose one of the predefined fonts `Monospaced`, `Serif`, `Sans Serif` or `Dialog`. Alternatively you can choose `Select font...` to select the font of your choice. A monospaced font is generally preferred to increase readability.


#### <a name="tlk-charset"></a> TLK Charset

Here you can choose how to decode text from the *dialog.tlk*.

`Autodetect Charset` attempts to choose the most fitting character set for the opened game. However, it doesn't always work reliably for non-Enhanced games using non-western character sets. In this case you can choose one of the many listed character sets that fits your game language.


#### <a name="tlk-language-ee-only"></a> TLK Language (EE only)

This option is only available for Enhanced Edition games. It allows you select the game language to use for representing text in Near Infinity. `Autodetect` attempts to determine the game language for the baldur.ini or falls back to English if not available.

**Note:** This option is limited to how text is represented in Near Infinity itself. It does not affect the games themselves.
