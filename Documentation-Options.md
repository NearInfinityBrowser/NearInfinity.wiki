1. [General](#general)
   - [Resources](#resources)
   - [Table Columns](#table-columns)
1. [Script Compiler](#script-compiler)
1. [Text Editor](#text-editor)
   - [BCS and BAF](#bcs-and-baf)
   - [Misc. Resource Types](#misc-resource-types)
1. [Dialog Tree Viewer](#dialog-tree-viewer)
1. [GUI and Text](#gui-and-text)


## Preferences

The Preferences dialog provides the means to change the general behavior of the application, such as visibility of resources, global color schemes, or how game resources are presented. The settings are divided into different categories.

### <a name="general"></a> General

[![Script editor](preview/ni-preferences-general.jpg "General category")](images/ni-preferences-general.png)

#### <a name="backup-on-save"></a> Backup on Save

Enabling this option instructs Near Infinity to make a backup of a resource whenever you save any modifications. Backups can be restored either by right-clicking on a resource in the navigation bar and selecting "Restore backup" from the context menu or by selecting a resource in the navigation bar and choosing [`Restore backup`](Documentation-File#restore-backup) from the `File` menu.


#### <a name="allow-launching-games"></a> Allow Launching Games

Enabling this option allows you to launch the game directly from Near Infinity. The game executable is determined based on the detected game. Custom executables can be defined by using [bookmarks](Documentation-Game#bookmarked-games).

![Launch Game button](images/ni-launch-game-button.png "Launch Game button")<br/>
*The "Launch Game" button can be found at the top of the resource selection panel.*

![Launch Game popup](images/ni-launch-game-popup.png "Launch Game popup")<br/>
*A popup menu shows up if more than one potential game executables are available.*


#### <a name="keep-view-after-copy-operation"></a> Keep View after Copy Operation

By default the `Add copy of` operation on a resource will automatically select the newly created file. Enable this option to keep the original file selected.


#### <a name="show-strrefs-in-view-tabs"></a> Show Strrefs in View Tabs

With this option enabled text strings will always be shown together with their associated string reference numbers.


#### <a name="show-colored-structures-in-edit-tabs"></a> Show Colored Structures in Edit Tabs

Enable this option to colorize substructures as well as their associated offset and count fields in Edit tabs of structured resources.


#### <a name="show-colored-blocks-in-raw-tabs"></a> Show Colored Blocks in Raw Tabs

With this option you can control whether data structures are colored in Raw tabs of structured resources.


#### <a name="display-sysinfo-at-startup"></a> Display System Information at Startup

With this option enabled Near Infinity will show detailed information about current version, Java Runtime, and available memory on the main panel while no game resource is opened in the main panel.


#### <a name="display-mem-usage-in-statusbar"></a> Display Memory Usage in Status Bar

With this option enabled the current memory usage will be shown in the status bar of the Near Infinity main window. This value is updated in regular intervals. **Note:** Changing this option requires a restart of Near Infinity to be effective.


#### <a name="confirm-opening-bookmarks"></a> Confirm Opening Bookmarked Games

With this option enabled a confirmation dialog is shown whenever you try to open a bookmarked game. **Note:** This option can also be changed in the confirmation dialog of bookmarked games themselves.


#### <a name="show-backup-warning-when-opening-string-table-editor"></a> Show Backup Warning When Opening String Table Editor

With this option enabled a warning dialog about making a backup of the "dialog.tlk" is shown when you open the string table editor. Disable this option to suppress the warning dialog.


#### <a name="remember-last-child-frame"></a> Remember Last Child Frame Size and Position

With this option enabled Near Infinity remembers current size and position of child windows on the screen. This information is only remembered across the current session and will be discarded whenever Near Infinity is closed.


#### <a name="show-creatures-on-main-panel"></a> Show Creatures on Main Panel

With this option enabled creatures from the currently opened game will progressively populate the main panel and perform all kinds of random actions. This option is primarily meant as a gimmick. **Note:** Changing this option requires a restart or refresh of Near Infinity to be effective.



### <a name="resources"></a> Resources

[![Script editor](preview/ni-preferences-resources.jpg "Resources category")](images/ni-preferences-resources.png)

#### <a name="ignore-read-errors"></a> Ignore Read Errors

Enable this option to prevent displaying error message dialogs when you attempt to open corrupted or unreadable resources. Error message will be displayed in the status bar instead.


#### <a name="show-unknown-resource-types"></a> Show Unknown Resource Types

Enable this option if you want to see resources with invalid filenames or resource types that are not supported by the current game or not (yet) recognized by Near Infinity at all.


#### <a name="show-search-names-in-resource-tree"></a> Show Search Names in Resource Tree

Enable this option to show search names in addition of resource names in the resource tree for selected resource types. Search names for `CRE`, `ITM`, `SPL` and `STO` resources are available for all games. Search names for `ARE` resources are available for Planescape Torment as well as Enhanced Edition games since patch 2.0. Other games will show search names only for selected `ARE` resources.


#### <a name="show-icons-in-resource-tree"></a> Show Icons in Resource Tree

Enable this option to show icons alongside names in the resource tree for BMP, ITM and SPL resources. **Caution:** This option may result in increased memory usage and noticeable lags on slower systems.


#### <a name="show-icons-in-resource-list"></a> Show Icons in Resource List

Enable this option to show icons alongside names in resource selection lists and tables for BMP, ITM and SPL resources as well as portrait thumbnails for characters in GAM resources. **Caution:** This option may result in increased memory usage and noticeable lags on slower systems.


#### <a name="show-overridden-files-in-bold-in-resource-tree"></a> Show Overridden Files in Bold in Resource Tree

If this option is enabled then resources that are listed in the *chitin.key* and are also available in the Override folder will be shown in **bold** in the resource tree. **Note:** This setting has no effect if overridden files are only shown in the override folder (see [`Show Override Files`](#show-override-files) in the "GUI and Text" category.)


#### <a name="autocheck-for-overrides"></a> Autocheck for Overrides

This option instructs Near Infinity to check whether resources have been overridden every time a resource has been requested. If this option is disabled then Near Infinity will only check for the existence of overridden resources after [opening a new game](Documentation-Game#open-game) or [refreshing the resource tree](Documentation-Game#refresh-tree).


#### <a name="use-last-available-ids-symbol-for-display"></a> Use Last Available IDS Symbol for Display

With this option enabled IDS entries with multiple symbolic names will display the last defined symbol in scripts, effects, and other resources. This option exists to ensure compatibility with WeiDU's behavior of resolving IDS symbols which shows the last available symbol by default. **Note:** You may need to refresh or restart the game for the option to take effect.


#### <a name="add-open-resource-option-to-text-resource-context-menus"></a> Add "Open resource" option to text resource context menus

With this option enabled text resources will provide an "Open resource" entry in the context menu that allows you to open a game resource matching the current text selection or the word under the text cursor position.


#### <a name="add-open-ids-symbol-option-to-text-resource-context-menus"></a> Add "Open IDS symbol" option to text resource context menus

With this option enabled text resources will provide an "Open IDS symbol" entry in the context menu that allows you to open an IDS resource and highlighting the entry matching the current text selection or the word under the text cursor position.


#### <a name="add-open-strref-option-to-text-resource-context-menus"></a> Add "Open strref" option to text resource context menus

With this option enabled text resources will provide an "Open strref" entry in the context menu that allows you to open a string reference matching the current text selection or the number under the text cursor position.


#### <a name="weidu-path"></a> WeiDU Path

This option allows you to choose a WeiDU binary to enable WeiDU-specific operations, such as a WeiDU Changelog on game resources. Near Infinity also checks the system path, the current game directory, as well as `./weidu_external/tools/weidu` and various system-specific subfolders if the WeiDU binary has not been specifically defined or does not exist.


### <a name="table-columns"></a> Table Columns

[![Script editor](preview/ni-preferences-table-columns.jpg "Table Columns category")](images/ni-preferences-table-columns.png)

#### <a name="show-field-offsets"></a> Show Field Offsets

This option adds a "Offset" column to structured resources in the "Edit" tab that displays the absolute offsets for each data field and substructure.


#### <a name="show-relative-field-offsets"></a> Show Relative Field Offsets

This option shows offsets relative to the parent structure in parentheses in the "Offset" column. It is only available for substructures. Requires the option `Show Field Offsets` to be enabled.


#### <a name="show-field-sizes"></a> Show Field Sizes

This option adds a "Size" column to structured resources in the "Edit" tab that displays the size of fields and substructures in bytes.


#### <a name="show-field-size-hex"></a> Field Size as Hex Number

If this option is enabled then field size values are displayed in hexadecimal notation. Requires the option `Show Field Sizes` to be enabled.


### <a name="script-compiler"></a> Script Compiler

[![Script editor](preview/ni-preferences-script-compiler.jpg "Script Compiler category")](images/ni-preferences-script-compiler.png)

#### <a name="autocheck-script-source"></a> Autocheck Script Source

Enabling this option instructs Near Infinity to automatically check each opened BCS resource for errors.


#### <a name="show-more-compiler-warnings"></a> Show More Compiler Warnings

With this option enabled the script compiler will generate an additional set of less severe warning messages.


#### <a name="autogen-script-comments"></a> Autogenerate Script Comments

Enable this option to show helpful comments containing creature/item/spell names or resolved string references.


### <a name="text-editor"></a> Text Editor

[![Script editor](preview/ni-preferences-text-editor.jpg "Text Editor category")](images/ni-preferences-text-editor.png)

#### <a name="show-spaces-and-tabs"></a> Show Spaces and Tabs

Enable this option to visualize spaces and tabs in the text editor.


#### <a name="show-end-of-line"></a> Show End of Line

Enable this option to visualize line breaks in the text editor.


#### <a name="show-highlighted-current-line"></a> Show Highlighted Current Line

Enable this option to highlight the current line with a different background color in the text editor.


#### <a name="show-line-numbers"></a> Show Line Numbers

Enable this option to show line numbers on the left side of the text editor.


#### <a name="tab-size"></a> Tab Size

This option defines the behavior of tab characters in text resources. Available options are:
- Expand by 2 Spaces
- Expand by 4 Spaces
- Expand by 8 Spaces


#### <a name="emulate-tabs-with-spaces"></a> Emulate Tabs with Spaces (Soft Tabs)

Enable this option to automatically convert tab characters into the required number of of spaces in text resources.


### <a name="bcs-and-baf"></a> BCS and BAF

[![Script editor](preview/ni-preferences-bcs-and-baf.jpg "Text Editor category")](images/ni-preferences-bcs-and-baf.png)

#### <a name="bcs-indentation"></a> Indentation

This option allows you to choose the indentation for formatted script sources when option [`Enable Automatic Indentation`](#bcs-enable-autoindent) is enabled.


#### <a name="bcs-color-scheme"></a> BCS Color Scheme

This option allows you to select a color scheme to apply to script sources when option [`Enable BCS Syntax Highlighting`](#bcs-enable-syntax-highlighting) is enabled.

The following color schemes are available:
- **Default:** A general-purpose default color scheme.
- **Dark:** A dark scheme based off of Notepad++'s Obsidian theme.
- **Druid:** A dark green color scheme.
- **Eclipse:** Mimics the default color scheme of the Eclipse IDE.
- **IntelliJ IDEA:** Mimics the default color scheme of IntelliJ IDEA.
- **Monokai:** A dark color scheme inspired by "Monokai".
- **Visual Studio:** Mimics the default color scheme of Microsoft Visual Studio.
- **BCS Light:** A light color scheme that is based on the WeiDU Syntax Highlighter for Notepad++.
- **BCS Dark:** A dark color scheme that is based on the WeiDU Syntax Highlighter for Notepad++.


#### <a name="bcs-enable-syntax-highlighting"></a> Enable BCS Syntax Highlighting

This option enables syntax highlighting for BCS script sources. This option affects `BAF`, `BCS` and `BS` resources as well as script blocks in `DLG` resources.


#### <a name="bcs-enable-code-folding"></a> Enable BCS Code Folding

This option enables the code folding feature for script sources. With this feature enabled you can hide or unhide blocks of code for better readability.


#### <a name="bcs-enable-autoindent"></a> Enable Automatic Indentation

With this option enabled script sources are automatically indented for improved readability.


### <a name="misc-resource-types"></a> Misc. Resource Types

[![Script editor](preview/ni-preferences-misc-resource-types.jpg "Text Editor category")](images/ni-preferences-misc-resource-types.png)

This category provides customization options for the following resource types and files:
- 2DA
- GLSL
- INI
- LUA
- MENU
- SQL
- Dialog.tlk (and DialogF.tlk)
- WeiDU.log (available on modded installations)


#### <a name="bcs-color-scheme"></a> Color Scheme

This option allows you to select a color scheme to apply to resource types and files listed above when option [`Enable Syntax Highlighting`](#misc-enable-syntax-highlighting) is enabled.

The following color schemes are available:
- **Default:** A general-purpose default color scheme.
- **Dark:** A dark scheme based off of Notepad++'s Obsidian theme.
- **Druid:** A dark green color scheme.
- **Eclipse:** Mimics the default color scheme of the Eclipse IDE.
- **IntelliJ IDEA:** Mimics the default color scheme of IntelliJ IDEA.
- **Monokai:** A dark color scheme inspired by "Monokai".
- **Visual Studio:** Mimics the default color scheme of Microsoft Visual Studio.


#### <a name="misc-enable-syntax-highlighting"></a> Enable Syntax Highlighting

This option enables syntax highlighting for all resource types and files listed above.


#### <a name="misc-enable-code-folding"></a> Enable Code Folding (GLSL only)

This option enables the code folding feature for GLSL resources. With this feature enabled you can hide or unhide blocks of code for better readability.


### <a name="dialog-tree-viewer"></a> Dialog Tree Viewer

[![Script editor](preview/ni-preferences-dialog-tree-viewer.jpg "Text Editor category")](images/ni-preferences-dialog-tree-viewer.png)

#### <a name="dlg-color-scheme"></a> Color Scheme

This option allows you to select a color scheme for display of dialog triggers and actions when option [`Enable Syntax Highlighting`](#dlg-enable-syntax-highlighting) is enabled.

The following color schemes are available:
- **Default:** A general-purpose default color scheme.
- **Dark:** A dark scheme based off of Notepad++'s Obsidian theme.
- **Druid:** A dark green color scheme.
- **Eclipse:** Mimics the default color scheme of the Eclipse IDE.
- **IntelliJ IDEA:** Mimics the default color scheme of IntelliJ IDEA.
- **Monokai:** A dark color scheme inspired by "Monokai".
- **Visual Studio:** Mimics the default color scheme of Microsoft Visual Studio.
- **BCS Light:** A light color scheme that is based on the WeiDU Syntax Highlighter for Notepad++.
- **BCS Dark:** A dark color scheme that is based on the WeiDU Syntax Highlighter for Notepad++.


#### <a name="dlg-enable-syntax-highlighting"></a> Enable Syntax Highlighting

This option enables syntax highlighting for dialog triggers and actions.


#### <a name="dlg-show-icons"></a> Show Icons

Enable this option to show a symbolic icon in front of each state and response node in the dialog tree to quickly tell them apart.


#### <a name="dlg-sort-states-by-weight"></a> Sort States by Weight

Enable this option to sort root states in the same order as they are processed by the game engine. Otherwise, they are sorted by state index as defined in the DLG resource.


#### <a name="dlg-always-show-state-0"></a> Always Show State 0

Enable this option to always show the first state of the DLG resource as a top-level state in the tree. May be useful for debugging purposes.


#### <a name="dlg-colorize-other-dialogs"></a> Show Colored Entries from Other Dialogs

Enable this option to colorize entries from external DLG resources.


#### <a name="dlg-break-cycles"></a> Break Cycles (NWN like tree)

Enable this option to breaks duplicate state/response cycles. They will instead link to the first available cycle. This option prevents infinite recursion in the dialog tree.


#### <a name="dlg-colorize-responses"></a> Use Different Color for Responses (PC replies)

Enable this option to colorize all response nodes.


#### <a name="dlg-show-tech-info"></a> Show State/Response Numbers

Enable this option to show state and response numbers in front of the respective nodes. This option greatly improves usability of the dialog tree.


### <a name="gui-and-text"></a> GUI and Text

[![Script editor](preview/ni-preferences-gui-and-text.jpg "Text Editor category")](images/ni-preferences-gui-and-text.png)

#### <a name="show-resourcerefs-as"></a> Application Log Level

This option specifies the minimum severity level for log messages to be shown in the debug console.

Available options:
- `Trace (fine-grained)`: *(Not recommended)* Log messages for all unexpected and many expected results which is useful only for developers.
- `Debug (diagnostic)`: Log messages for diagnostic purposes which can be relevant for troubleshooting issues with the application.
- `Information (recommended)`: Log helpful information as well as warnings and errors.
- `Warning`: Log only warnings and errors. Choose this option to reduce the amount of messages without losing relevant information.
- `Error`: Log only error messages.
- `Disabled (not recommended)`: This option disables logging completely.


#### <a name="show-resourcerefs-as"></a> Show ResourceRef As

This option controls how resources that also provide search names (such as `CRE`, `ITM` or `SPL`) are listed in resource reference lists.

Available formats:
- `Resource Name`
- `Resource Name (Search Name)`
- `Search Name (Resource Name)`


#### <a name="show-override-files"></a> Show Override Files

This option controls how resources are filtered in the resource tree.

Available modes:
- `In ??? Folders (CRE, SPL, ...)`: All resources are listed in the tree folders of their corresponding type (`CRE`, `SPL`, ...).
- `In Override Folder`: All resources in the "override" folder are shown in the "Override" tree folder, regardless of their type.
- `Split Between ??? and Override Folders`: All resources indexed by *chitin.key* are shown in the tree folders of their corresponding type (`CRE`, `SPL`, ...). All other resources are shown in the "Override" tree folder.


#### <a name="default-structure-display"></a> Default Structure Display

This option controls which tab is displayed by default when you open a structured resource (such as `ARE`, `CRE`, `ITM` or `SPL`).

Available options: `View` and `Edit`.


#### <a name="scale-global-font-size"></a> Scale Global Font Size

This option allows you to globally scale all displayed text in Near Infinity. It can be used to compensate default text size on scaled desktops for HiDPI displays. For best results choose the same or a similar scale factor as for your desktop. You may have to restart Near Infinity for the changes to take effect.

**Note:** This option is most effective when set to the desired scale factor, in combination with [`Override UI Scaling`](#override-ui-scaling-enabled) enabled and UI scale factor set to 100 %.


#### <a name="text-font"></a> Text Font

This option lets you choose the text font for structured and textual resources. You can select one of the predefined fonts `Monospaced`, `Serif`, `Sans Serif` or `Dialog`. Alternatively, you can choose `Select font...` to select and customize the font of your choice. A monospaced font is generally preferred for improved readability.


#### <a name="tlk-charset"></a> TLK Character Encoding

This option allows you to select a character set for decoding text strings in *Dialog.tlk*.

The following options are available:
- **Autodetect Charset**: This is the preferred choice. Near Infinity will automatically determine the correct character set based on game type and heuristics. Choose a specific character set only if you notice character decoding errors.
- **UTF-8:** Character set for the Enhanced Editions of Baldur's Gate, Icewind Dale and Planescape Torment (all languages.)
- **Windows-1252:** Character set for English and many other Romance and Germanic languages, such as Spanish, Portuguese, French, and German.
- **Windows-1251:** Character set that covers languages using the Cyrillic script, such as Russian, Ukrainian, Bulgarian, Serbian Cyrillic, and other languages.
- **Windows-1250:** Character set for Central European and Eastern European languages, such as Czech, Polish, Hungarian, and Slovene.
- **Windows-31J:** Character set for Japanese text.
- **GBK:** Character set for Simplified Chinese text.
- **Big5-HKSCS:** Character set for Cantonese and Traditional Chinese text (may not be fully compatible.)
- **IBM-949:** Character set for Korean text.

The remaining character sets are mostly listed for completeness, but are also valid choices if the predefined options don't produce the desired result.


#### <a name="tlk-language-ee-only"></a> TLK Language (EE only)

This option is only available for Enhanced Edition games. It allows you select the game language to use for representing text in Near Infinity. `Autodetect` attempts to determine the game language for the *baldur.ini* or *baldur.lua*, and falls back to English this information is not available.

**Note:** This option controls only how text is represented in Near Infinity. It does not affect the games themselves.


#### <a name="look-and-feel"></a> Look and Feel

This option allows you to choose how to render the graphical user interface (GUI) of Near Infinity. By default Near Infinity uses the native Java GUI (`Metal`), which is available for all platforms. However, you can choose between several more types.

**Note:** Look and Feel themes marked with an asterisk (\*) are compatible with the "Follow system color scheme" option.

**Examples:**

[![Look and Feel: Metal](preview/gui-scheme-metal.jpg "Look and Feel: Metal")](images/gui-scheme-metal.png)<br/>
*Look & Feel: Metal (all platforms)*

[![Look and Feel: Metal](preview/gui-scheme-flatlaf-dark.jpg "Look and Feel: FlatLaf Dark")](images/gui-scheme-flatlaf-dark.png)<br/>
*Look & Feel: FlatLaf Dark (all platforms)*

[![Look and Feel: Metal](preview/gui-scheme-flatlaf-macos-light.jpg "Look and Feel: FlatLaf macOS Light")](images/gui-scheme-flatlaf-macos-light.png)<br/>
*Look & Feel: FlatLaf macOS Light (all platforms)*

[![Look and Feel: Windows](preview/gui-scheme-native-windows.jpg "Look and Feel: Windows")](images/gui-scheme-native-windows.png)<br/>
*Look & Feel: Native (Windows only)*

[![Look and Feel: macOS](preview/gui-scheme-native-macos.jpg "Look and Feel: macOS")](images/gui-scheme-native-macos.png)<br/>
*Look & Feel: Native (macOS only)*

[![Look and Feel: Linux](preview/gui-scheme-native-linux.jpg "Look and Feel: GTK+")](images/gui-scheme-native-linux.png)<br/>
*Look & Feel: Native (Linux only)*


#### <a name="follow-system-color-scheme"></a> Follow system color scheme

With this option enabled a light or dark mode theme will be automatically chosen based on the system's color scheme.

**Note:** Only Look and Feel themes marked with an asterisk (\*) are compatible with this feature.


#### <a name="override-ui-scaling-enabled"></a><a name="override-ui-scaling-factor"></a> Override UI Scaling

Enable this option to override the global desktop scaling with a custom scale factor. Enable this option with a scale factor of `100 %` to ensure that text and graphical content, such as BAM animations or tilesets, is rendered pixel exact without additional scaling. It is most effective with the option [`Scale Global Font Size`](#scale-global-font-size) set to the same or a similar scale factor as for the desktop.

**Note:** This option is only available if Near Infinity is running on Java 9 or later.
