1. [Backup on Save](#backup-on-save)
1. [Ignore Override](#ignore-override)
1. [Ignore Read Errors](#ignore-read-errors)
1. [Show Unknown Resource Types](#show-unknown-resource-types)
1. [Show Hex Offsets](#show-hex-offsets)
1. [Autocheck for Overrides](#autocheck-for-overrides)
1. [Show StrRefs in View Tabs](#show-strrefs-in-view-tabs)
1. [Show Icons in DLG Tree Viewer](#show-icons-in-dlg-tree-viewer)
1. [Show Colored Blocks in Raw Tabs](#show-colored-blocks-in-raw-tabs)
1. [Script Compiler](#script-compiler)
1. [Text Editor](#text-editor)
1. [Show ResourceRefs As](#show-resourcerefs-as)
1. [Show Override Files](#show-override-files)
1. [Default Structure Display](#default-structure-display)
1. [Look and Feel](#look-and-feel)
1. [Text Font](#text-font)
1. [TLK Charset](#tlk-charset)
1. [TLK Language (EE only)](#tlk-language-ee-only)


## Options Menu

[](backup-on-save)
#### Backup on Save

Enabling this option instructs Near Infinity to make a backup of a resource whenever you save any modifications. Backups can be restored either by right-clicking on a resource in the navigation bar and selecting "Restore backup" from the context menu or by selecting a resource in the navigation bar and choosing [`Restore backup`](Documentation-File#restore-backup) from the `File` menu.


[](ignore-override)
#### Ignore Override

This option instructs Near Infinity to ignore any files found in the override folder(s) of the game. It can be used to inspect resources in their original state.


[](ignore-read-errors)
#### Ignore Read Errors

Enable this option to prevent displaying error message dialogs when you attempt to open corrupted or unreadable resources. Error message will be displayed in the status bar instead.


[](show-unknown-resource-types)
#### Show Unknown Resource Types

Enable this option if you want to see resources with invalid filenames or resource types that are not supported by the current game or not (yet) recognized by Near Infinity at all.


[](show-hex-offsets)
#### Show Hex Offsets

This option adds a third column to structured resources in the "Edit" tab which displays the absolute offsets for each data field.


[](autocheck-for-overrides)
#### Autocheck for Overrides

This option instructs Near Infinity to check whether resources have been overridden each time a resource has been requested. If this option has been disabled then Near Infinity will only check for the existence of overridden resources after [opening a new game](Documentation-Game#open-game) or [refreshing the resource tree](Documentation-Game#refresh-tree).


[](show-strrefs-in-view-tabs)
#### Show StrRefs in View Tabs

If this option is enabled you can see the string reference numbers for each string in game resources.

[](show-icons-in-dlg-tree-viewer)
#### Show Icons in DLG Tree Viewer

This option controls whether to show small graphical icons in front of state or reply nodes in the DLG tree view tab.


[](show-colored-blocks-in-raw-tabs)
#### Show Colored Blocks in Raw Tabs

With this option you can control whether data structures are colored in Raw tabs of structured resources.


[](script-compiler)
#### Script Compiler

- **Autocheck BCS** Enabling this option instructs Near Infinity to automatically check each opened BCS resource for errors.
- **Show more compiler warnings** With this option enabled the script compiler will generate an additional set of less severe warning messages.


[](text-editor)
#### Text Editor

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
  - **Enable Syntax Highlighting for GLSL** enables or disables syntax highlighting for GLSL resources.
  - **Enable Syntax Highlighting for LUA** enables or disables syntax highlighting for LUA resources.
  - **Enable Syntax Highlighting for SQL** enables or disables syntax highlighting for SQL resources.
  - **Enable Syntax Highlighting for text strings** enables or disables syntax highlighting for text strings from the dialog.tlk.
  - **Enable Code Folding for GLSL** enables or disables the code folding feature for GLSL resources. With this feature you can hide or unhide blocks of code for better readability.
- **Show Spaces and Tabs** displays special symbols to identify spaces and tabs in the text editor.
- **Show End of Line** displays special symbols for line breaks.
- **Show Highlighted Current Line:** If enabled text resources display a different background color for the line containing the text cursor.
- **Show Line Numbers** displays line numbers on the left margin of the opened text file if enabled.

[](show-resourcerefs-as)
#### Show ResourceRefs As

Controls how resource names that contain a search name as well (such as `CRE`, `ITM` or `SPL` resources) are listed in resource reference lists.

**Available formats:** `Filename`, `Filename (Name)` and `Name (Filename)`.


[](show-override-files)
#### Show Override Files

Controls how to filter resources in the navigation bar that can be found in the override folder(s) of the game.

**Available formats:**
- `In ??? Folders (CRE, SPL, ...)`: All resources of supported types are put into their respective type folders (`CRE`, `SPL`, ...).
- `In Override Folder`: All resources are put into the `Override` folder in the navigation bar regardless of type.
- `Split Between ??? and Override Folders`: Only new resources are put into the `Override` folder of the navigation bar. Game resources which have been overridden are placed into their respective type folders (`CRE`, `SPL`, ...).


[](default-structure-display)
#### Default Structure Display

Controls which tab is displayed by default when you open a structured resource (such as `ARE`, `CRE`, `ITM` or `SPL`).

Available options: `View` and `Edit`.


[](look-and-feel)
#### Look and Feel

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


[](text-font)
#### Text Font

Lets you choose the text font for structured or textual resources. You can either choose one of the predefined fonts `Monospaced`, `Serif`, `Sans Serif` or `Dialog`. Alternatively you can choose `Select font...` to select the font of your choice. A monospaced font is generally preferred to increase readability.


[](tlk-charset)
#### TLK Charset

Here you can choose how to decode text from the *dialog.tlk*.

`Autodetect Charset` attempts to choose the most fitting character set for the opened game. However, it doesn't always work reliably for non-Enhanced games using non-western character sets. In this case you can choose one of the many listed character sets that fits your game language.


[](tlk-language-ee-only)
#### TLK Language (EE only)

This option is only available for Enhanced Edition games. It allows you select the game language to use for representing text in Near Infinity. `Autodetect` attempts to determine the game language for the baldur.ini or falls back to English if not available.

**Note:** This option is limited to how text is represented in Near Infinity itself. It does not affect the games themselves.
