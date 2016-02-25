1. <a href="#new-resource">New Resource</a>
1. <a href="#open-in-new-window">Open in New Window</a>
1. <a href="#export">Export...</a>
1. <a href="#add-copy-of">Add Copy Of...</a>
1. <a href="#rename">Rename...</a>
1. <a href="#delete">Delete</a>
1. <a href="#restore-backup">Restore backup</a>


## File Menu

<a name="new-resource" />
#### New Resource

This submenu contains a list of available resource types. Select one of them to create a new resource of that type from scratch.

**Note:** The saved resource is not automatically detected by the internal resource cache or the navigation bar. You may have to refresh the resource tree, either via menu [`Game->Refresh Tree`](Documentation-Game#refresh-tree) or the shortcut `F5`, or restart Near Infinity.


<a name="open-in-new-window" />
#### Open in New Window

This option opens a duplicate view of the selected resource in a child window. Alternatively you can right-click on the selected resource in the navigation bar and select `Open in new window` from the context menu.


<a name="export" />
#### Export...

By selecting this option you can create a copy of the selected resource under a different name.

**Note:** Modifications made to the currently selected resource are not exported unless saved.

**Note 2:** The saved resource is not automatically registerd as an internal resource. You have to refresh the resource tree either via menu [`Game->Refresh Tree`](Documentation-Game#refresh-tree) or its shortcut `F5`.


<a name="add-copy-of" />
#### Add Copy Of...

This option works similar to [`Export...`](#export). However, you can only choose the file name without extension and the resource is automatically saved into the game's override folder. You don't have to refresh the resource tree either.


<a name="rename" />
#### Rename...

This option enables you to rename the selected resource. It is only supported for resources present as actual file in any of the override folders.


<a name="delete" />
#### Delete

With this option you can delete the selected resource from the file system. Only resources present as actual file in any of the override folder will be removed.


<a name="restore-backup" />
#### Restore backup

This option allows you to undo the latest changes made to the currently selected resource. It is only available if you saved the resource previously with [`Options->Backup on save`](Documentation-Options#backup-on-save) enabled.
