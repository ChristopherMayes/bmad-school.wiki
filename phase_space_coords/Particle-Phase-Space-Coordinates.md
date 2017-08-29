### **Particle Phase Space Coordinates**

Given a particle at some point on its trajectory, there is a reference frame on the reference orbit at some **s** value such that
the particle's position is in the x-y plane with z = 0. The particle's motion can be described using the coordinates as a function of **s**:

    (x(s), y(s), Px(s), Py(s), Pz(s), t(s))

where P is the momentum

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/phase_space_coords/local-coords.gif" width="400"></img>


For tracking purposes, canonical phase space coordinates are used:

    (x, px, y, py, z, pz)

where

<pre>
    px = Px / P0
    py = Py / P0
    pz = (P - P0) / P0
    z  = c * &beta; * (t_ref - t)
</pre>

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

Example lattice:

    beginning[beta_a] = 10.   ! m  a-mode beta function
    beginning[beta_b] = 10.   ! m  b-mode beta function
    beginning[e_tot] = 10e6   ! eV
    parameter[geometry] = open  ! or closed

    beam_start[y] = 0.01
    beam_start[px] = 0.06
    beam_start[pz] = -0.2

    b: sbend, L = 0.5, g = 1    ! g = 1 / bending_radius
    q: quadrupole, L = 0.6, k1 = 10

    lat: line = (b, q)      ! List of lattice elements
    use, lat                ! Line used to construct the lattice

Running Tao shows:

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/phase_space_coords/phase0.gif" width="600"></img>

    Tao> change beam_start px 0.04
               Old           New    Old-Design    New-Design         Delta
          0.060000      0.100000      0.000000      0.040000      0.040000    BEAM_START


<img src="https://github.com/ChristopherMayes/bmad-school/wiki/phase_space_coords/phase1.gif" width="600"></img>

View Orbits with **show lattice**

    Tao> show lat
          Values at End of Element:
     Index  name      key                       s       l    beta     phi    eta  orbit     beta     phi    eta  orbit    Track_State
                                                                a       a      a  x [mm]       b       b      b  y [mm]
         0  BEGINNING Beginning_Ele         0.000     ---   10.00   0.000   0.00   0.000   10.00   0.000   0.00  10.000   Alive
         1  B         Sbend                 0.500   0.500    7.62   0.069   0.20  28.889    8.51   0.069   0.01   9.201   Alive
         2  Q         Quadrupole            1.100   0.600    3.60   3.153   0.11 -18.477  138.05   0.112  -0.00  36.926   Alive
         3  END       Marker                1.100   0.000    3.60   3.153   0.11 -18.477  138.05   0.112  -0.00  36.926   Alive
     Index  name      key                       s       l    beta     phi    eta  orbit     beta     phi    eta  orbit    Track_State
                                                                a       a      a  x [mm]       b       b      b  y [mm]
          Values at End of Element:


or **show element**

    Tao> show ele 0
     Element #                0
     Element Name: BEGINNING
     Key: Beginning_Ele
    
    ... etc...
    
    Orbit:  Positron   State: Alive
             Position[mm] Momentum[mrad]        Spin   |
      X:       0.00000000   100.00000000               | Particle [sec]:      0.00000000E+00  E_tot;  8.0059E+06
      Y:      10.00000000     0.00000000               | Part-Ref [sec]:      0.00000000E+00  PC:     7.9895E+06
      Z:       0.00000000  -200.00000000               | (Ref-Part)*Vel [m]:  0.00000000E+00  Beta:    0.997961
