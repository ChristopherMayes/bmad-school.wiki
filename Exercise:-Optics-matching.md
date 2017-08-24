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
2) Make tao variables to control K1 for all of these quads. Have these variables bound to the keyboard. 

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/example1/key_bounds.png" width="400"></img>

    beta.a = 0
    alpha.a = 0
    beta.b = 0
    alpha.b = 0
    eta.x = 0
    etap.x = 0



