This page explains how to use the Atrium viewpoint on Capella to apply the ATRIUM process. This is not the documentation of the code.

If the viewpoint is not yet compiled, packaged, and imported in Capella, refer to [Cloning, Opening and Compiling this project](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/Cloning,-Opening-and-Compiling-this-project) and then [General process of creating a viewpoint for Capella](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/General-process-of-creating-a-viewpoint-for-Capella) (packaging part).

## Atrium process
To understand how to use the viewpoint created there, it is mandatory to know what is the Atrium Process. The easiest way is probably to read the paper "ATRIUM - Architecting Under Uncertainty".

## Opening the UI
Once the viewpoint is correctly imported, a new tool named "Open Atrium UI" appears in the palette. This will only appears while editing a [LAB] Logical Architecture Blank. Click on "Open Atrium UI" then click again on any Capella Element in the diagram. This will open the Atrium process UI. (Note that it will also add 7 containers on the diagram that could be hidden immediatly with ctrl+h while selecting them, see [Data storage location](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/Data-storage-location) for more details.)

![](Images/AtriumUI.jpg)

It is  made out of 5 tabs (listed from right to left):
### Tab4. Linking CFA to Assumptions
The comboBox at the top of the tab allows you to chose any created Assumptions. After that, all CFAs are sorted between linked and unlinked to that assumption. Thanks to the buttons, you can add a remove the link between a CFA and an Assumption.

### Tab3. Edit Assumptions, ODD, FR
First, note that all Capella Element in the EMF are listed in a list on the bottom right corner. Those element will be coupled with Failure mode (the list above) to create Component Failure Alternative. **However, the creation will occur only when the UI starts.** (and it may take some time (~10sec) depending on the number of Capella elements and failure modes that are being processed).

All four other lists (Assumptions, Operational Design Domain, Functional Requirements and Failure), are filled simply using the different buttons. Additionally, double-clicking on any element will open an editing window.
The creation of ODD or FR will automatically proceed to the creation of an assumption. The two objects will be linked forever, that is to say that the deletion of one of the two elements will lead to the deletion of the other.

### Tab2. Edit DG, sDG, DA, CFA
The three lists (Design Goal, Sub-Design Goal and Design Alternative) work the same way as on the other tab. However, the list of CFA is filled automatically, from all the combinations created from both lists of Capella Element and Failure Mode. Double-clicking on any element will open an editing window.
Sometimes the combination {Capella element + Failure Mode} is not applicable. A CFA can be flagged as Non Applicable in its editing window. This will prevent that CFA to appear ever again on the CFA list. It is impossible to undo that in the UI, but looking in the project explorer of Capella is still possible, and double-clicking on it will still open a UI to un-tick the box.

### Tab1. Linking DG with DA and sDG
Here the whole display of the tab depends on the Design Goal selection in the combo box on top. After selecting one, all Design Alternative and Sub-Design Goals should be displayed either unlinked or linked to the Design goal. Everything is saved instantaneously. Moreover, the order of linked object is kept and saved, so that allow the ranking of elements linked to the DG, especially with Sub-Design Goals.

### TAb0. Linking DG and Assumptins to CFA
This tab is based on the same scheme as the last one, except for the addition of an extra combo box. Indeed, CFA are linked with a unique Design Goal that can be chosen with the corresponding combo box.

## Using ElementNewDevelopment and ElementLegacy
Those two methods are meant to declare one Capella Element as "New Development" or "Legacy", according to the Atrium syntax. Visually, the Atrium viewpoint display the "New Development" elements in red and "Legacy" elements in green.
So, clicking on "ElementNewDevelopment" then on a capella element will paint this element in red. This feature is not used much, but the purpose of that was to declare an element as "New Development" or "Legacy" programmatically with the Atrium UI. So for now only the visual part is coded.