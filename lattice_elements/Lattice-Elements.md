### **General Syntax for Defining a Lattice Element**

    <lattice_name>: <element_type>, <param1> = <val1>, <param2> = <val2>, ...

Example:

    d: drift, l = 1.2   ! 1.2 m drift space
		m: marker           ! Marker elements have length

Notes:
* List of element types with their associated parameters are in the Bmad manual.
* Syntax is generally case insensitive (file names are an exception).

***
### **Quadrupole Elements**

Example: 

    parameter[p0c] = 1e9  ! Set reference momentum * c_light in eV.
    q1: quad, l = 0.6, k1 = 0.14
    q2: quad, l = 0.6, b1_gradient = parameter[p0c] * 0.14 / c_light

Can either set the quadrupole field gradient (via b1_gradient) or the normalized gradiant (via k1).
Roughly, the angular deflection an on-energy particle with offset x from the centerline feels going through the quad is

    delta x' = k1 * l

Notes:
* Positive k1 gives focusing in the horizontal plane and defocusing in the vertical plane.
* If k1 is specified, Bmad will compute b1_gradient and vice versa.
* To tilt a quadrupole use the **tilt** parameter.

***
### **Bend Elements**

 <img src="https://github.com/ChristopherMayes/bmad-school/wiki/lattice_elements/bend.gif" width="600"></img>

**rbends** are "rectangular" shaped bending magnets and **sbends** are "sector" shaped bending magnets.

Main Bend parameters are:

|            |                                  |
|   -----    | ----                             |
| **angle**  | Bending angle &alpha; (radians). |
| **rho**    | Bending radius (m).              |
| **g**      | Bending strength = 1 / rho.      |
| **l**      | length of element. Note: For an **rbend**, **l**  is the chord length!  |
| **e1/e2**  | Face rotation angles (radians).  |

Example:

    b: sbend, l = 3.2, angle = 90*deg, e1 = b[angle]/2, e2 = b[angle]/2

Notes:
* **angle**, **rho**, **g** and **l** are not all independent. You must specify two and only two (and not **rho** and **g** together) and Bmad will compute the other two.
* Internally, Bmad converts all **rbends** to **sbends**. Never search for **rbends** when running Tao. You will not find any.
* When an **rbend** is converted to an **sbend**, **l** -> **l_chord**.
