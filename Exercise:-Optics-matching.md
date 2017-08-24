This exercise will teach you to match Twiss parameters at the end of a section. It is very similar to the files in tao/examples/optics_matching/ in the Bmad distribution. 

Let's start with a 10 MeV beam:

    parameter[lattice] = "Tao optics matching example"
    beginning[beta_a] = 5
    beginning[beta_b] = 5

    parameter[geometry] = open
    parameter[e_tot] = 10e6

and write tao.init and lattice files to do the following

***
1) Make a 5 m long section, and place 20 cm long quads similar to
<img src="https://github.com/ChristopherMayes/bmad-school/wiki/example1/quad_layout.png" width="400"></img>

***
2) Make tao variables to control K1 for all of these quads. Have these variables bound to the keyboard. Use the keys to manipulate the quad strengths, so that the beta function plot looks something like:

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/example1/key_bounds.png" width="400"></img>

***
3) Optimize these quads to satisfy the following conditions at the end of your lattice:
    
    beta.a = 0
    alpha.a = 0
    beta.b = 0
    alpha.b = 0
    eta.x = 0
    etap.x = 0
    
Try doing this with two different optimizers:

    set global optimizer = lmdif

or 

    set global optimizer = de

To easily reset the lattice:

    set lattice model = design

***
4) Remove the quads, and add bends to the layout in the form of a chicane

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/example1/chicane_layout.png" width="400"></img>


   



