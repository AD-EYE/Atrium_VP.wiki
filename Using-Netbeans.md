The Atrium Viewpoint is mainly a UI to run the Atrium Process. That UI has not been coded manually, but generated from a external software : NetBeans.

Version used : Apeache NetBeans IDE 12.0 ([Download page](https://netbeans.apache.org/download/index.html))

## Open and edit the project in NetBeans
### Opening
The folder AtriumGUI on this repository can and should be opened with Netbeans. This is the only use of that folder that has nothing to do with the viewpoint.

This project is made out of 3 .java files. 

* AtriumProcess.java
* EditingAssusmptions.java
* EditingPanel.java

![](Images/NetbeansProject.jpg)

Each files can either be viewed as "Design" or "Source". The goal of Netbeans is to edit by drag-and-dropping the frame in the "Design" view, while the code is being generated in "Source".

### Editing
The three windows are designed with the Grid Bag Layout, that allows re-sizable element to be created, according to the width and length of the panel. To edit the design, it is more effective to right-click on the panel and select Customize Layout... . But this feature creates a lot of lines in the "Source" tab, which is not a big deal as long as it will be just copy/pasted on Capella Studio.

## Copy/paste the code properly onto Capella Studio
### For EditingPanel and EditingAssumptions
For those two files, it is very easy to copy and paste the generated code. Indeed, the only interesting generated code is the initComponents() method. Simply replace exactly that only method, along with variable declaration at the end of the file.

### For AtriumProcess.java
It is a bit more complicated for this file, as most of the handlers have been merged together and some initializations have been overridden. Once again, the only interesting part is in initComponents().

Nonetheless, it is not that messy, as the extra parts are commented on Capella Studio.
1. First paste all the variable declaration at the start of initComponents().
2. Right under, three lists are overridden. It is followed by other modified initializations, all of this should probably not be modified.
3. Right after, all the listeners have been added to the different Swing objects. That should not be modified as well.
4. At the end of the declaration of all those ActionListener, the initComponents() method from NetBeans can be pasted there. There might be some minor changes to be done, but that should be obvious (additional <>, duplicate variable...).
 
