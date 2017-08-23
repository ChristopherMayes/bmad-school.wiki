### **Setup**

The following is a very simple Bmad lattice:

    beginning[beta_a] = 10.   ! m
    beginning[beta_b] = 10.   ! m
    beginning[e_tot] = 10e6   ! eV
    parameter[geometry] = open  ! or closed

    d: drift, L = 0.5
    b: sbend, L = 0.5, g = 1, e1 = 0.01, e2 = 0.02
    q: quadrupole, L = 0.6, k1 = 0.23

    lat: line = (d, b, q)
    use, lat

Using the above as content, create a file 'lat.bmad' and run tao on the command line:

     > tao -lat lat.bmad

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/intro_bmad_tao/init.gif" width="400"></img>

 
***
### **To get a list of Tao commands**

    Tao> help

    Type 'help <command>' for help on an individual command
    Available commands:
      alias                             read
      call                              restore
      change                            reinitialize
      clip                              run_optimizer
      continue                          scale
      derivative                        set
      end_file                          show
      exit                              single_mode
      flatten                           spawn
    ... etc...

***
### **To show a list of elements in the lattice**

    Tao> show lat
          Values at End of Element:
     Index  name      key                       s       l    beta     phi    eta  orbit     beta     phi    eta  orbit    Track_State  lord_status
                                                                a       a      a  x [mm]       b       b      b  y [mm]
         0  BEGINNING Beginning_Ele         0.000     ---   10.00   0.000   0.00   0.000   10.00   0.000   0.00   0.000   Alive        NOT_A_LORD
         1  D         Drift                 0.500   0.500   10.03   0.050   0.00   0.000   10.03   0.050   0.00   0.000   Alive        NOT_A_LORD
         2  B         Sbend                 1.000   0.500    7.87   0.104   0.12   0.000   10.00   0.100   0.00   0.000   Alive        NOT_A_LORD
         3  Q         Quadrupole            1.600   0.600    3.50   0.217   0.40   0.000   10.64   0.159   0.00   0.000   Alive        NOT_A_LORD
         4  END       Marker                1.600   0.000    3.50   0.217   0.40   0.000   10.64   0.159   0.00   0.000   Alive        NOT_A_LORD
     Index  name      key                       s       l    beta     phi    eta  orbit     beta     phi    eta  orbit    Track_State  lord_status
                                                                a       a      a  x [mm]       b       b      b  y [mm]
          Values at End of Element:

Note: "show lat" (like many other commands) has lots of optional parameters to customize the table of information printed.

    Tao> help show lat
    Syntax:
      show lattice {-0undef} {-all} {-attribute <attrib>} {-base}
          {-blank_replacement <string>}  {-branch <name_or_index>}
          {-custom <file_name>} {-design} {-floor_coords} {-lords} {-middle}
          {-no_label_lines} {-no_tail_lines} {-no_slaves} {-orbit} {-radiation_integrals}
          {-remove_line_if_zero <column #>} {-s <s1>:<s2>} {-tracking_elements}
          {<element_list>}

    Show a table of Twiss and orbit data, etc. at the specified element locations. The default
    is to show the parameters at the exit end of the elements. To show the parameters in the
    ... etc...

***
### **To Show Parameters of a Lattice Element**

    Tao> show ele b   ! or: show ele 2
     Element #                2
     Element Name: B
     Key: Sbend
     Sub Key: SBend
     S_start, S:    0.500000,    1.000000
     Ref_time:  3.340005E-09
    
     Attribute values [Only non-zero/non-default values shown]:
        1   L                            =  5.0000000E-01 m
        6   G                            =  1.0000000E+00 1/m
        8   RHO                          =  1.0000000E+00 m
       13   SPIN_FRINGE_ON               =  T (1)
       19   E1                           =  1.0000000E-02 rad
       20   E2                           =  2.0000000E-02 rad
       29   L_SAGITTA                    =  3.1087578E-02 m
			 ... etc...
    
    Twiss at end of element:
                              A              B            Cbar                        C_mat
      Beta (m)         7.87064432     9.99974729  |   0.00000000   0.00000000      0.00000000   0.00000000
      Alpha            3.93634109     0.20027369  |   0.00000000   0.00000000      0.00000000   0.00000000
      Gamma (1/m)      2.09573455     0.10401358  |   Gamma_c =   1.00000000       Mode_Flip = F
      Phi (rad)        0.10395730     0.09991742            X              Y              Z
      Eta (m)          0.12241744     0.00000000     0.12241744     0.00000000    -0.01796326
      Etap             0.48187421     0.00000000     0.48187421     0.00000000     0.00000000
    
    Orbit:  Positron   State: Alive
             Position[mm] Momentum[mrad]        Spin   |
      X:       0.00000000     0.00000000               | Particle [sec]:      3.34000451E-09  E_tot;  1.0000E+07
      Y:       0.00000000     0.00000000               | Part-Ref [sec]:      0.00000000E+00  PC:     9.9869E+06
      Z:       0.00000000     0.00000000               | (Ref-Part)*Vel [m]:  0.00000000E+00  Beta:    0.998694

***
### **Show Plot Page Parameters**

    Tao> show plot
    plot_page parameters:
      %size                         = 500     600
      %n_curve_pts                  = 401
      %text_height                  = 12.000
    ... etc...

    Templates:
       Plot                                    Description
       ----------------------------            -------------------
       alpha                                   Twiss alpha function
       b_div_curl                              Magnetic Field Divergence and Curl along orbit
       b_field                                 Magnetic Field Along Orbit
       beta                                    Twiss beta function
       bunch_sigma_xy                          Bunch transverse sigmas
       bunch_R1_R2                             Bunch phase space plot. R1, R2 -> x, px, y, py, z, or pz. EG: bunch_z_pz
       cbar                                    Cbar coupling matrix
       dbeta                                   Chromatic normalized beta beat
    ... etc...

                                                   Location on Page
    Plot Region         <-->  Plot                 x1    x2    y1    y2
    -----------               -----------------------------------------
    layout              <-->  lat_layout          0.00  1.00  0.00  0.15
    r11                 <-->                      0.00  1.00  0.15  1.00
    r12                 <-->                      0.00  1.00  0.58  1.00
    r22                 <-->                      0.00  1.00  0.15  0.58
    r13                 <-->  beta                0.00  1.00  0.72  1.00
    r23                 <-->  dispersion          0.00  1.00  0.43  0.72
    r33                 <-->  orbit               0.00  1.00  0.15  0.43
    r14                 <-->                      0.00  1.00  0.79  1.00
    ... etc...

The plot window is divided up into regions:

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/intro_bmad_tao/plot-page.gif" width = "400">

***
### **Place a Template Plot on the Plot Window**

    Tao> place r22 floor_plan

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/intro_bmad_tao/floor.gif" width="400"></img>


***
### **Scale a Plot**

		Tao> scale beta 




