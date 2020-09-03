Once compiled, the project is using a dozen of folders. Nonetheless, most of them are generated, and the two only modified folders are the one in the git repository (org.polarsys.capella.vp.atrium.vpdsl and org.polarsys.capella.vp.atrium.design). Thus, this page is describing the file structure in those two folders.

## Vpdsl folder
There are no big surprises in that folder which corresponds to what was described in [General process of creating a viewpoint for Capella](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/General-process-of-creating-a-viewpoint-for-Capella).
* Data.vptext is describing the different classes in Atrium
* UI.vptext and conf.vptext have not been modified much from the auto-generation
* Diagram.vptext is describing how the list are sometimes displayed on a LAB. Most importantly, some OpenAction are created at the bottom of that file, which are described in the second folder of the project. The main OpenAction is openSwing, which will, as the label describes, open the Atrium UI.

## Design Folder


