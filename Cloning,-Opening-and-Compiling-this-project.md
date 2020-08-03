This is the source code of the Atrium Viewpoints. Thus, the viewpoint should be compiled and packaged before being used. Refer to [General process of creating a viewpoint for Capella](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/General-process-of-creating-a-viewpoint-for-Capella) to know how to do this.

However, you might have trouble opening the Atrium project, and here is the troubleshoot page.

## Cloning location and how to open the project
 Even if there are probably many ways of importing a project in Capella Studio, here is what I have done every time :
1. Open Capella Studio, create a new workspace
2. Close Capella Studio
3. Clone this whole repository inside the workspace
4. ReOpen Capella Studio
5. Import project -> directory inside workspace -> Atrium_VP

## Compiling the project
With a right click on the small vptext file, you should be able to compile the project. However, some errors might appear, that are easy to solve (check the "problem" view) : 
### Missing src folder
Two folders might lack a src folder. Just create empty folders named "src" by right-clicking on each folder and Eclipse will be happy: 