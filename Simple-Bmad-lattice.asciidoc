The following is a very simple Bmad lattice:

    beginning[beta_a] = 10.   ! m
    beginning[beta_b] = 10.   ! m
    beginning[e_tot] = 10e6   ! eV
    parameter[geometry] = open

    d: drift, L = 1
    b: sbend, L = 0.5, g = 0.1, e1 = 0.01, e2 = 0.02
    q: quadrupole, L = 0.6, k1 = 0.23

    lat: line = (d, b, q)
    use, lat

Using the above as content, create a file 'lat.bmad' and run tao:

     > tao -lat lat.bmad

<img src="https://github.com/ChristopherMayes/bmad-school/blob/master/concepts/bmad_tao_intro/tao.gif" width="48"></img>
/concepts/bmad_tao_intro/tao.gif
 