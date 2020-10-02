This repository contains the source code of the Atrium Viewpoint. Thus, the viewpoint should be compiled and packaged before being used. Refer to [General process of creating a viewpoint for Capella](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/General-process-of-creating-a-viewpoint-for-Capella) to know how to do this.

However, trouble can happen opening the Atrium project, and here is the troubleshoot page.

## Cloning location and how to open the project
 Even if there are probably many ways of importing a project in Capella Studio, here is what is working at the moment :
1. Open Capella Studio, create a new workspace
2. Close Capella Studio
3. Clone this whole repository inside the workspace
4. ReOpen Capella Studio
5. Import project -> directory inside workspace -> Atrium_VP

## Compiling the project
With a right click on the small vptext file, the project can be compiled with "Generate Viewpoint". However, some errors might appear, that are easy to solve (check the "problem" view) :
### "Generate Viewpoint" not appearing
That option only appear on the Atrium.spec.vptext file. However, it is sometimes not recognize as a file describing a viewpoint. If the keyword "Viewpoint" is not recognize by Eclipse (red line under the word), close and reopen the folder in the Project Explorer, it should fix the issue.

## Packaging the viewpoint
Once the viewpoint is generated, it can be packaged and placed in the Capella dropin folder. How to package the viewpoint is described [there](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/General-process-of-creating-a-viewpoint-for-Capella#generating-testing-packaging).