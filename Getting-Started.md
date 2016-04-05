1. <a href="#installing-near-infinity">Installing Near Infinity</a>
  1. <a href="#building-near-infinity-manually">Building Near Infinity manually</a>
1. <a href="#starting-near-infinity">Starting Near Infinity</a>
1. <a href="#first-steps">First Steps</a>
  1. <a href="#how-to-navigate-to-resources">How to Navigate to Resources</a>
  1. <a href="#how-to-edit-resources">How to Edit Resources</a>
  1. <a href="#how-to-search-for-resources">How to Search for Resources</a>

<a name="installing-near-infinity" />
## Installing Near Infinity

Near Infinity doesn't have to be installed. You can simply put the file `NearInfinity.jar` into a folder of your choice. For ease of use you can put it directly into the root folder of your game installation. That way you don't have to manually select which game to open as described in the chapter [First steps](#first-steps).

A [Java Runtime Environment](http://www.java.com/en/download/) (JRE) is needed to run it, however. Current Near Infinity releases require Java 8 or higher. It is highly recommended to install a 64-bit JRE if you're running a 64-bit operating system.


<a name="building-near-infinity-manually" />
#### Building Near Infinity manually

You can also build Near Infinity from source by yourself. That way you can use the latest features without having to wait for the next official release.

The following tools are required for the build process:
- [Java SE Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) - Near infinity requires version 8 or higher. Make sure that the `bin` folder is in your path.
- [Apache Ant](http://ant.apache.org/)

See the `Project` section of the [Download and Links](Home#download-and-links) chapter to find out where you can download the latest Near Infinity sources.

Open a text console, change to the root directory of the (unpacked) Near Infinity sources (where you can find the `build.xml`) and execute `ant`:
```bash
cd NearInfinity
ant
```
That's it. After a successful building process you should find the resulting `NearInfinity.jar` in the same folder.


<a name="starting-near-infinity" />
## Starting Near Infinity

Simply double click on `NearInfinity.jar` in your file manager or select "Open" from the context menu for that file.

Alternatively you can start Near Infinity directly with the following command from a console or terminal:
```bash
java -jar NearInfinity.jar
```


<a name="first-steps" />
## First Steps

If you placed `NearInfinity.jar` somewhere outside of your game's root folder Near Infinity will open a dialog where you have to select the file `chitin.key` from the game's root folder if you start it for the first time. This step is automatically taken care for you if you started `NearInfinity.jar` from the game's root folder.

After you have successfully selected a game you should see a navigation bar at the left side containing a number of folders called `ARE`, `BAM`, `BCS`, and so on. You should also see the game name in Near Infinity's window title.


<a name="how-to-navigate-to-resources" />
#### How to Navigate to Resources

The most direct way to select a game resource is by using the navigation bar on the left side. Internal resources are filtered by type while resources added by mods can be found in a folder named `override` or spread out over the type folders. You can change how overridden files are filtered by [`Options Menu->Show Override Files`](Documentation-Options#show-override-files).

On top of the navigation bar you can find a quick search button ([[images/magnify16.png]]). Clicking on it opens a popup panel where you can enter the desired resource name. A dynamic list will show you all files matching the currently entered text. Simply select the entry in the list and press enter to open the resource. Alternatively you can click either of the three buttons next to the search field to open the selected resource in the main window, a separate window or cancel the whole search operation.

In many cases you don't know the actual name of the resource. In this case you can try your luck with one of the many search options found in the [`Search Menu`](Documentation-Search).

For `CRE`, `ITM`, `SPL` or `STO` files you can open [`Search Menu->CRE/ITM/SPL/STO...`](Documentation-Search#cre-itm-spl-sto) and enter the full or partial name in the search field. Select the resource type and click on the Search button or press Enter to execute the search.

To search for keywords in text files you can select [`Search Menu->Text Search`](Documentation-Search#text-search) followed by the resource type to search.

To search for certain string references used in dialogs or descriptions you can select [`Search Menu->StringRef...`](Documentation-Search#stringref).

The [`Search Menu->Extended search...`](Documentation-Search#extended-search) allows you to search for one or more keywords or values in any given field of structured resources.


<a name="how-to-edit-resources" />
#### How to Edit Resources

There are several ways to edit game resources depending on the resource type. For structured resources (such as `ARE`, `CRE`, `EFF`, `GAM`, `ITM`, `SPL`, `STO`, or `WED`) Near Infinity provides an [`Edit` tab](Documentation#the-edit-tab) where you can edit resources on a high abstraction level, as well as a [`Raw` tab](Documentation#the-raw-tab) where you can edit resources on binary level without restrictions. Text-based resources (such as `2DA`, `BCS` or `IDS`) can usually be edited in a text editor or a specialized version of it.

Sometimes editing capabilities are not very obvious like it is the case for graphical resources (`BAM`, `BMP`, `MOS` or `TIS`). In these cases Near Infinity provides one or more export options which allow you to save the resource in a resource format that is editable by third-party applications such as graphics editors. To convert them back into the original graphics format you can use one of the options provided by [`Tools menu->Convert`](Documentation-Tools#convert). `BAM` resource can also be edited directly in the integrated [BAM Converter](Documentation-Tools-BAM-Converter).

Near Infinity is also able to view and edit files of unknown or unsupported format. In this case you can edit them on binary level in the `Raw` tab or edit them as text in the `Edit` tab. Be careful when using the text editor though. Binary files will most likely be corrupted if you attempt to edit them in that way. For that reason you have to activate the `Edit` tab manually if you want to use it.


<a name="how-to-search-for-resources" />
#### How to Search for Resources

Near Infinity provides many options to search for resources. Many of them are described in more detail in the [`Search Menu` Documentation](Documentation-Search) while others are accessible from the opened resource files themselves. This chapter deals with searching for resource references.

Many game resources are referenced by other resources in various ways. For example, `CRE`, `ITM` or `SPL` resources are commonly referenced in script files, either directly or indirectly. `ARE` resources can refer to related `BCS`, `WED` and even `CRE` or `ITM` resources, while `ARE` resources themselves can be referenced in script files again.

For that reason you can find a `Find...->references to this file` or `Find references...` button at the bottom of View or Edit tabs for almost every resource type. This option enables you to check whether the current resource is referenced by any other resources of the game. A selection dialog allows you restrict the search to specific resource types. By default the most relevant types are already preselected. However, you can freely enable or disable resource types on the list, either manually or by using the buttons at the bottom.

Depending on the size of the game installation it will take a while for the search to complete. If the search was successful you will be presented with a list of hits. By selecting an entry and clicking on `Open` or `Open in new window` you can directly jump to the resource and, in many cases, even to the relevant position within the resource. A `Save...` button allows you to save the results into a text file.
