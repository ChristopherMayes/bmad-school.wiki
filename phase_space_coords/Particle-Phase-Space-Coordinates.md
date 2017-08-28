### **Particle Phase Space Coordinates**

Given a particle at some point on its trajectory, there is a reference frame on the reference orbit at some **s** value such that
the particle's position is in the x-y plane with z = 0. The particle's motion can be described using the coordinates as a function of **s**:

    (x(s), y(s), Px(s), Py(s), Pz(s), t(s))

where P is the momentum

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/phase_space_coords/local-coords.gif" width="400"></img>


For tracking purposes, canonical phase space coordinates are used:

    (x, px, y, py, z, pz)

where

    px = Px / P0
    py = Py / P0
    pz = (P - P0) / P0
    z  = c * &beta; * (t_ref - t)

where 
* **P0** is the reference momentum, 
* **&beta;** is the velocity of the particle, 
* **t_ref(s)** is the time the reference particle reaches the point **s**.

Notes:
* For a bunch of particles at a given **s** position, in general the particles will have differing **t**.
* If the reference particle has the same &beta; value as a particle, canonical **z** will be the longitudinal distance 
the particle is with respect to the reference particle.


<img src="https://github.com/ChristopherMayes/bmad-school/wiki/phase_space_coords/CoordinateSystem1.png" width="400"></img>


***
###Example###

