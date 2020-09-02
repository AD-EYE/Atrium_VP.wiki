After running the Atrium process (or at least some iterations of it), the Atrium UI generate some objects, such as CFA, Assumptions ... That data is stored in the capella file .melodymodeler.

### Lists
Each Atrium element (Assumption, CFA, DG, sDG, DA, Failure, ODD and FR) are stored inside lists. This has been chosen to improve the readability and the export of the generation.
Those lists can be found in the Capella project explorer, under Logical Architecture > Structure. Each elements can be accessed and modified from here. The lists can also be displayed on a LAB diagram but that is not very useful, so consider using ctrl+h while selecting all the lists to hide those.
Thus the only interesting thing is where those lists are created exactly. 

### The melodymodeler
That file is basically the description of the EMF. The project explorer in Capella describes roughly what is written in this XML file.

The lists are stored under :

```
<ownedModelRoots xsi:type="org.polarsys.capella.core.data.capellamodeller:SystemEngineering" ......>
        <ownedArchitectures xsi:type="org.polarsys.capella.core.data.la:LogicalArchitecture" ......>
                    <ownedFunctionPkg xsi:type="org.polarsys.capella.core.data.la:LogicalFunctionPkg" .....>
                            <ownedExtensions xsi:type="Atrium: ....>
```

There are a few things to note about that location :
* First, it is in the .melodymodeler of a specific project, so while using libraries it may not reach that location.
* The lists are stored under the Logical Architecture, which make sense as the viewpoint works now only at this level. But it is completely possible to extend this use at the level of the system.
* All lists are packed together there, which will make the export easier if someone chose to parse directly the file. 


