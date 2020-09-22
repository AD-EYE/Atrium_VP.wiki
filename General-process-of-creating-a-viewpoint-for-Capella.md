##  Goal
The purpose of this page is to describe how to add in Capella the wanted viewpoints. 

##  Software
Two softwares will be used : Capella and Capella Studio. Java version jre-8u221 is mandatory to run Capella, and can be downloaded on the Oracle website.

Capella : https://www.eclipse.org/capella/download.html

Capella Studio : https://www.eclipse.org/capella/download.html (same link, but at the bottom of the page)

This wiki page has been written using Capella version 1.4.0 and Capella Studio version 1.4.0.

An additional software has been used to generated automatically UI related code : Netbeans, described in its own [wiki page](https://gits-15.sys.kth.se/AD-EYE/Atrium_VP/wiki/Using-Netbeans).

## Creating a new viewpoint
In Capella studio, create a new DSL viewpoint project, targeting the Capella platform :

[[Images/new_DSL_project.png]]

 3 writable files should have been created :
   - **_myViewpoint_.spec.vtext** : which is the main file that will include the other files
   - **_myViewpoint_.conf.vtext** : (which should be generated entirely)
   - **_myViewpoint_.data.vtext** : which describes the global architecture of the viewpoint

With the help of [this video](https://youtu.be/lhNvmjHRa0o) or [this one](https://youtu.be/NWCyKsPfc2Y), along with what can be found on this small [Kitalpha Wiki](https://wiki.eclipse.org/Kitalpha/viewpoint), it should be possible to describe the wanted architecture of the viewpoint in the data.vtext file. (the shortcut for the content assist is CTRL+Space).

Regarding the syntax, learning from both videos and the Wiki should hopefully be enough, but installing all the Capella add-ons from the [official page](https://www.eclipse.org/capella/addons.html) and look at the source code can also help. To do that, extract the files from _CapellaInstallationFolder_/capella/eclipse/dropins/_addonname_/eclipse/plugins/org.polarsys.capella.vp._name_.vpdsl\__version_ and go into the "model" folder.

Following the videos, generate automatically the **_myViewpoint_.ui.vtext** file that summarize what should be displayed on the User Interface of the viewpoint (what should appear on a double-click on your viewpoint in a Capella diagram). It probably won't have to be changed much.

Next, you have to generate automatically the **_myViewpoint_.diagram.vtext** file that describe how you want the viewpoint to appear in a Capella diagram. Most importantly, you have to specify which diagram you wish to extend (extended-diagram: PhysicalArchitectureBlank, for instance). Then each node, container and boredered node of your viewpoint is described. This is also here that you could add some visual feedback with methods (see [this moment](https://youtu.be/lhNvmjHRa0o?t=1022) of the video) .Finally, the basic actions of the Capella palette (create a node, drop it, delete it), are automatically generated at the bottom of this file for each nodes. Moreover, you can add here OpenActionService, which are used to trigger custom code in the OpenActionService.java file.

Note that you can also add a **_myViewpoint_.services.vtext** to declare rules and services.

## Generating, testing, packaging
 1) While on **_myViewpoint_.spec.vtext**, right click on the code and select "generate viewpoint". It will allow you to test your viewpoint before packaging it.

 2) Select run configurations..., right click on eclipse>New configuration, and select the following settings to simulate the Capella environment.

[[Images/run_configuration.png]]

 3) Run some tests, continue editing the package as long as you are not happy with it.

 4) Once you are done, right click on **_myViewpoint_.spec.vtext** and select "generate and package viewpoint". Copy and paste the generated folder in your Capella dropins folder.

 5) Launch Capella, make sure the viewpoint manager is open with Window>Show View>Others...>Kitalpha>Viewpoints Manager. Then double click on the wanted diagram to select it. Reference your viewpoint by right-clicking on it and selecting "Reference" in the viewpoint manager, then enable the view of your viewpoint with the following icon as shown below. The tools you created should now appear in the palette, and you can place your nodes in the diagram the way you implemented it.

[[Images/viewpoint_layer_button.png]]