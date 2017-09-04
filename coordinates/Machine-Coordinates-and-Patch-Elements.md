### **Coordinate Systems**

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/coordinates.gif" width="600"></img>

There are three coordinate systems:
* The **global** (also called **floor**) coordinate system is independent of the accelerator and is 
"attached" to the building the accelerator is in. Typically, the Y-axis is taken to be pointing vertically up
and (X, Z) is the horizontal plane.
* The **global** coordinate system is not convenient for describing where particles are as they move
through the lattice. For this the **local** (also called **laboratory**, also called **reference**) curvilinear coordinate 
system is used to describe particle positions and also to describe the nominal position of the lattice elements.
* Elements can be shifted from their nominal position ("misalignments"). So to describe things like
electric and magnetic fields or apertures (which depend upon the elements actual position),
**element body** coordinates are used. 
The **element body** coordinates are the coordinates attached to the physical element. Without any "misalignments",
the **element** coordinates corresponed to the **laboratory** coordinates.

***
### **Element Body Coordinate Types

For all elements, the element body coordinates has an **entrance** coordinate frame, and an **exit**
coordinate frame. 

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/element-coord-frame.gif" width="600"></img>

There are
three types of elements:
* With **straight** elements (like **drift** and **quadrupole**, etc.) the **entrance** and **exit** coordinates are co-linear.
* With **bend** (**sbend** and **rbend**) elements the entrance and exit coordinates lie on a
circle. The default transformation from entrance to exit coordinates is a rotation about the **-y** axis. 
* With **patch** elements the exit coordinates can be arbitrarily positioned with respect to the entrance coordinates
(see below).

***
### **Construction of the Local Coordinate System**

The **local** coordinate system is constructed by taking the ordered list of lattice elements and connecting the **exit** frame
of one element to the **entrance** frame of the next (just like LEGO blocks).

    lat: line = (A, B, C)

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/element-stream.gif" width="300"></img>

***
### **Patch Element Parameters**

There are six parameters that are used to set the placement of the **exit** frame relative to the **entrance** frame
for a patch element:

    x_offset, y_offset, z_offset
    x_pitch, y_pitch
    tilt

The transformation from entrance coordinates to exit coordinate is:

0. Initially the exit coordinates cooincide with the entrance coordinates.
0. The origin of the exit coordinates is translated by (**x_offset**, **y_offset**, **z_offset**)
0. The **x_pitch** and **y_pitch** rotations (in radians) are applied. The **x_pitch** rotation rotates the **+z** axis
towards the **+x** axis (rotation around the +y axis). The **y_pitch** rotation rotates the **+z** axis
towards the **+y** axis (rotation around the -x axis).
0. The **tilt** rotation (in radians) rotates the exit coordinates around the +z axis.

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/patch.gif" width="600"></img>

Note:
* For elements like quadrupoles, drifts, etc., the **x_offset**, **y_offset**, **z_offset**, 
  **x_pitch**, **y_pitch**, and **tilt** parameters are used to misalign the element.
* For elements like quadrupoles, drifts, etc., the misalignment parameters, unlike a **patch** do not affect
the reference orbit.

***
### **Laboratory Coordinates Relative to Global Coordinates**

The any given **s** position, the **local** coordinate system is described with respect to the **global** coordinate system
by 6 parameters:
* (**X**, **Y**, **Z**) position
* **&theta;** azimuth angle in the (X, Z) plane.
* **&phi;** elevation angle
* **&psi;** roll angle.

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/global-coords.gif" width="500"></img>

Note:
* The default is for the beginning of the lattice (s = 0) is to have the local (x, y, z) aligned with the 
global (X, Y, Z).

***
### **Example**

    beginning[beta_a] = 10.   ! m  a-mode beta function
    beginning[beta_b] = 10.   ! m  b-mode beta function
    beginning[e_tot] = 10e6   ! eV
    parameter[geometry] = open  ! or closed

    b: sbend, L = 0.5, g = 1    ! g = 1 / bending_radius
    p: patch, z_offset = 1, x_pitch = pi/4
    q: quadrupole, L = 0.6, k1 = 0.23

    lat: line = (b, p, q)   ! List of lattice elements
    use, lat                ! Line used to construct the lattice

Run Tao with the command

    place r11 floor

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/coordinates/tao-patch.gif" width="500"></img>


    Tao> show ele p -floor

    ... ... ...

    Global Floor Coords at End of Element:
                       X           Y           Z       Theta         Phi         Psi
    Reference    -0.60184     0.00000     1.35701     0.28540     0.00000     0.00000   ! Position without misalignments
    Actual       -0.60184     0.00000     1.35701     0.28540     0.00000     0.00000   ! Position with offset/pitch/tilt misalignments
    delta Ref    -0.47943     0.00000     0.87758     0.78540     0.00000     0.00000   ! Delta with respect to last element


