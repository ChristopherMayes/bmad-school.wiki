The following is a very simple Bmad lattice

    beginning[beta_a] = 10.   ! m
    beginning[beta_b] = 10.   ! m
    beginning[e_tot] = 10e6   ! eV
    parameter[geometry] = open

    d: drift, L = 1

    lat: line = (d)
    use, lat

Create a file 'lat.bmad' and run tao:
    >tao -lat lat.bmad
 