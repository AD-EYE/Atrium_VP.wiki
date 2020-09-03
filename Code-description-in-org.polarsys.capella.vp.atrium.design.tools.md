## OpenActionService.java
Three functions called in Atrium.diagram.vptext are described there :
* ElementNewDevelopment -> give the state of "New development" to a capella Element (and thus paint it in red according to what is written in the diagram file).
* ElementLegacy -> give the state of "Legacy" to a capella Element (and thus paint it in green according to what is written in the diagram file).
* openSwing -> create the object AtriumProcess and give as an parameter the EObject that has been clicked

## AtriumProcess.java
This file describe the behavior of the AtriumProcess class. This class has a main role : it must open a UI with 3 different windows. It must parse the project EMF to fill the UI with element. Then, the user can modify some element in the project EMF.

Here is the constructor of that class :
````
public AtriumProcess(EObject element) {
		domain = TransactionUtil.getEditingDomain(element);
		
		sortAtriumElementOnce(element);
		updateCFA();
		initComponents();
		//a bunch of update of display
		
		myAssumptionEditor = new EditingFrameAssumption(this);
		myEditor = new EditingPanel(this);
		
		this.setVisible(true);
	}
````
So, line by line :
* The constructor first retrieve the domain of transaction from the given element. That domain will allows the write transactions on the Capella EMF.
* sortAtriumElementOnce(element) : The goal of that function is to parse the whole EMF to fill up the global list of elements. After that, the instance of Atrium process can handle capella elements, all the AtriumBasicElement (DG,DA,...), as well as all the list of those element (the_Assumption_list, ...). If one or more of those lists are missing, the function create them.


## EditingPanel.java

## EditingFrameAssumption.java

## AutoCompletion.java