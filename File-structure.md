Once compiled, the project is using a dozen of folders. Nonetheless, most of them are generated, and the two only modified folders are the one in the git repository (org.polarsys.capella.vp.atrium.vpdsl and org.polarsys.capella.vp.atrium.design). Thus, this page is describing the file structure in those two folders.

## Vpdsl folder
There are no big surprises in that folder which corresponds to what was described in [General process of creating a viewpoint for Capella](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/General-process-of-creating-a-viewpoint-for-Capella).
* Data.vptext is describing the different classes in Atrium
* UI.vptext and conf.vptext have not been modified much from the auto-generation
* Diagram.vptext is describing how the list are sometimes displayed on a LAB. Most importantly, some OpenAction are created at the bottom of that file, which are described in the second folder of the project. The main OpenAction is openSwing, which will, as the label describes, open the Atrium UI.

## Design Folder
Four packages are contained inside that folder :
* The package org.polarsys.capella.vp.atrium.design.service.tools contains the OpenActionService.java file that contains the called functions (especiallly openSwing). Then OpenSwing creates the AtriumProcess object that uses the 4 other files in that package.
* The packages org.polarsys.capella.vp.atrium.design.service.tools and org.polarsys.capella.vp.atrium.design.service.edges contains some files that implement a behavior of a specific Capella object each (Container, Node (LF), Assumption, Functional exchange). That behavior (a color change) is mostly unused for now, but the feature still exist.
* Finally the package  org.polarsys.capella.vp.atrium.design contains a auto-generated code Activator.java that has not been modified.

Thus, only one package has to be documented : org.polarsys.capella.vp.atrium.design.service.tools. The 5 files and their contents are described in the next section.

