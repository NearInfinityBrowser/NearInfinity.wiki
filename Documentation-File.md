1. [New Resource](#new-resource)
1. [Open in New Window](#open-in-new-window)
1. [Open Biffed Resource in New Window](#open-biffed-resource-in-new-window)
1. [Find references...](#find-references)
1. [Export...](#export)
1. [Add Copy Of...](#add-copy-of)
1. [Rename...](#rename)
1. [Delete](#delete)
1. [Restore backup](#restore-backup)
1. [Generate WeiDU changelog](#generate-weidu-changelog)


## File Menu

#### <a name="new-resource"></a> New Resource

This submenu contains a list of available resource types. Select one of them to create a new resource of that type from scratch.

**Note:** The saved resource is not automatically detected by the internal resource cache or the resource tree. You may have to refresh the resource tree, either via menu [`Game > Refresh Tree`](Documentation-Game#refresh-tree) or the shortcut `F5`. Alternatively restart Near Infinity.


#### <a name="open-in-new-window"></a> Open in New Window

This option opens a duplicate view of the selected resource in a child window. Alternatively you can right-click on the selected resource in the resource tree and select `Open in new window` from the context menu.


#### <a name="open-biffed-resource-in-new-window"></a> Open Biffed Resource in New Window

This option attempts to open the biffed version of the selected resource in a child window. That allows you to inspect resources in their original state. Alternatively you can right-click on the selected resource in the resource tree and select `Open biffed resource in new window` from the context menu.


#### <a name="find-references"></a> Find references...

This option enables you to check whether the selected resource is referenced by any other resources of the game. A selection dialog allows you to restrict the search to specific resource types. By default the most relevant types are already preselected. However, you can freely enable or disable resource types on the list, either manually or by using the buttons at the bottom of the dialog.


#### <a name="export"></a> Export...

By selecting this option you can create a copy of the selected resource under a different name in a folder of your choice.

**Note:** Modifications made to the currently selected resource are not exported unless saved.

**Note 2:** The exported resource is not automatically registered as an internal resource if it's located in any of the override folders. You have to refresh the resource tree either via menu [`Game > Refresh Tree`](Documentation-Game#refresh-tree) or its shortcut `F5`.


#### <a name="add-copy-of"></a> Add Copy Of...

This option works similarly to [`Export...`](#export). However, you can only choose the file name without extension and the resource is automatically saved into the game's override folder. You don't have to refresh the resource tree either.


#### <a name="rename"></a> Rename...

This option enables you to rename the selected resource. It is only supported for resources present as actual file in any of the override folders.


#### <a name="delete"></a> Delete

With this option you can delete the selected resource from the file system. Only resources present as actual file in any of the override folder will be removed.


#### <a name="restore-backup"></a> Restore backup

This option allows you to undo the latest changes made to the currently selected resource. It is only available if you saved the resource previously with [`Options > Backup on save`](Documentation-Options#backup-on-save) enabled.


#### <a name="generate-weidu-changelog"></a> Generate WeiDU changelog

This option performs a WeiDU Changelog operation on modified game resources and presents the result in a table. This option requires the WeiDU binary to perform the operation. See [Preferences](Documentation-Options#weidu-path) for more information.
