### **Coordinate Systems**


<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/coordinates.gif" width="600"></img>

There are three coordinate systems:
* The **global** (also called **floor**) coordinate system is independent of the accelerator and is 
"attached" to the building the accelerator is in.
* The **local** (also called **laboratory**) curvilinear coordinate system describes the nominal position
of the lattice elements.
* The **element body** coordinates are the coordinates attached to the physical element. Without any "misalignments",
the **element** coordinates corresponed to the **laboratory** coordinates.

Note: Misalignments are not covered here.

***
### **Construction of the Local Coordinate System**

The element body coordinates has an **entrance** coordinate frame, and an **exit** coordinate frame. There are
three types of elements:
* With **straight** (**drift** and **quadrupole**, etc.) elements the **entrance* and **exit** coordinates are co-linear.
* With **bend** (**sbend** and **rbend**) elements the entrance and exit coordinates lie on a circle. The default axis
of rotation of the transformation from entrance to exit coordinates is the **-y** axis. 
* With **patch** elements the exit coordinates can be arbitrarily positioned with respect to the entrance coordinates.

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/element-coord-frame.gif" width="600"></img>

The **local** coordinate system is constructed by taking the ordered list of lattice elements and connecting the **exit** frame
of one element to the **entrance** frame of the next (just like LEGO blocks).

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/element-stream.gif" width="300"></img>

***
### **Patch Element Parameters**
