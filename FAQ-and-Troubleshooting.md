This section of the Wiki deals with frequently asked questions or problems you may encounter when using Near Infinity.
<br />
<br />
<a name="maps-opened-in-the-area-viewer" />
#### Maps opened in the Area Viewer of Near Infinity are black or don't open at all.

The area viewer is very memory intensive. It can happen if you have installed a 32-bit version of the Java Runtime Environment (JRE) or your system has insufficient memory. One way to reserve more memory for Near Infinity is by running the tool **`Hide NI DOS`**. It starts Near Infinity with enhanced memory settings. You can find the link somewhere in the first post of [this topic](http://www.shsforums.net/topic/45358-nearinfinity/?p=490464).

Alternatively you can start Near Infinity manually from the command line with additional Java parameters:
```bat
java.exe -Xms512m -Xmx1024m -XX:PermSize=128m -XX:MaxPermSize=128m -XX:NewSize=128m -XX:MaxNewSize=128m -jar "NearInfinity.jar"
```

On Windows you can also set system-wide parameters in the Java Control Panel dialog found in the Windows Control Panel. Select the "Java" tab and click on the "View" button. It should contain at least one Java entry. Enter the following parameters in the field "Runtime parameters" of that entry: `-Xms512m -Xmx1024m -XX:PermSize=128m -XX:MaxPermSize=128m -XX:NewSize=128m -XX:MaxNewSize=128m`.

----

<a name="i-can-see-the-following-message" />
#### I can see the following message in NI's Debug Console: `WARNING: Could not open/create prefs root node Software\JavaSoft\Prefs at root 0x80000002. Windows RegCreateKeyEx(...) returned error code 5.`

This message may come up on Windows if Near Infinity can't create a registry key for storing its own settings for some reason. To solve this issue open the registry by calling `regedit.exe` and navigate to the key `HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft`. Create a new key `Prefs` by right-clicking on `JavaSoft`, selecting `New`→`Key` and entering the text `Prefs` into the edit field if there isn't one.
Navigate to the key `HKEY_CURRENT_USER\Software\JavaSoft` and check whether the key `Prefs` is present. If it is not then create a new key the same way as described before.

----
