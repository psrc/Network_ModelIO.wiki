# Running Network-IO Tool in ArcMap

## To Edit Network:
- add geodatabase layers to ArcMap (e.g., TransRefEdges set)
- check out your personal version (see Stefan to create one)
- make edits via standard editor toolbar

## Reconcile Edits with master network
- add and open "versioning" toolbar
- in edit mode, click "reconcile" to see if your edits conflict with edits on other branches
- if there are no errors, or the errors were automatically resolved, click "post" to push changes to master network. 

## To Build an Emme Network for travel models:
- Add PSRC Editor toolbar
- make sure the topology layer is not first in the catalog list; move it down a few steps
- select links by attribute "Active Link > 0"
- start editor mode in the PSRC toolbar, click the right-most bunny icon to run the Node Scanner, which check that all active links have an IJ node
- process takes ~1 hour, yields text field call SumStats.txt directly in the C drive. The output describes errors that were automatically fixed or require manual repair. 
- After repairing the issues and re-running the Node Scanner, build the Emme network (left-most bunny icon)


