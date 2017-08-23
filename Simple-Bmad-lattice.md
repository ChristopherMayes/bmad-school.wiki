### **Setup**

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

Using the above as content, create a file 'lat.bmad' and run tao on the command line:

     > tao -lat lat.bmad

<img src="https://github.com/ChristopherMayes/bmad-school/wiki/concepts/bmad_tao_intro/tao.gif" width="400"></img>

 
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
         1  D         Drift                 1.000   1.000   10.10   0.100   0.00   0.000   10.10   0.100   0.00   0.000   Alive        NOT_A_LORD
         2  B         Sbend                 1.500   0.500   10.21   0.149   0.01   0.000   10.21   0.149   0.00   0.000   Alive        NOT_A_LORD
         3  Q         Quadrupole            2.100   0.600    9.57   0.209   0.04   0.000   11.27   0.206   0.00   0.000   Alive        NOT_A_LORD
         4  END       Marker                2.100   0.000    9.57   0.209   0.04   0.000   11.27   0.206   0.00   0.000   Alive        NOT_A_LORD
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
 S_start, S:    1.000000,    1.500000
 Ref_time:  5.010007E-09

 Attribute values [Only non-zero/non-default values shown]:
    1   L                            =  5.0000000E-01 m
    6   G                            =  1.0000000E-01 1/m
    8   RHO                          =  1.0000000E+01 m
   13   SPIN_FRINGE_ON               =  T (1)
   19   E1                           =  1.0000000E-02 rad
   20   E2                           =  2.0000000E-02 rad
   29   L_SAGITTA                    =  3.1248372E-03 m
   30   L_CHORD                      =  4.9994792E-01 m
   31   L_HARD_EDGE                  =  5.0000000E-01 m
   33   ANGLE                        =  5.0000000E-02 rad         2.8648 deg
   43   B_FIELD                      =  3.3312831E-03 T
   47   PTC_CANONICAL_COORDS         =  1.0000000E+00
   50   DELTA_REF_TIME               =  1.6700023E-09 sec
   53   P0C                          =  9.9869355E+06 eV            BETA            =  0.998693547
   54   E_TOT                        =  1.0000000E+07 eV            GAMMA           =  1.9569512E+01
   65   INTEGRATOR_ORDER             = 6
   66   NUM_STEPS                    = 8
   67   DS_STEP                      =  6.2500000E-02 m

         TRACKING_METHOD              =  Bmad_Standard
         MAT6_CALC_METHOD             =  Bmad_Standard
         SPIN_TRACKING_METHOD         =  Tracking
         PTC_INTEGRATION_TYPE         =  Matrix_Kick
         FIELD_CALC                   =  Bmad_Standard
         APERTURE_AT                  =  Exit_End
         OFFSET_MOVES_APERTURE        =  F
         SYMPLECTIFY                  =  F
         FIELD_MASTER                 =  F
         CSR_CALC_ON                  =  T

Slave_status: NOT_A_CHILD
Lord_status:  NOT_A_LORD

Twiss at end of element:
                          A              B            Cbar                        C_mat
  Beta (m)        10.20971962    10.21485219  |   0.00000000   0.00000000      0.00000000   0.00000000
  Alpha           -0.12957817    -0.11937228  |   0.00000000   0.00000000      0.00000000   0.00000000
  Gamma (1/m)      0.09959044     0.09929167  |   Gamma_c =   1.00000000       Mode_Flip = F
  Phi (rad)        0.14890626     0.14891441            X              Y              Z
  Eta (m)          0.01249740     0.00000000     0.01249740     0.00000000     0.00370849
  Etap             0.05000417     0.00000000     0.05000417     0.00000000     0.00000000

Orbit:  Positron   State: Alive
         Position[mm] Momentum[mrad]        Spin   |
  X:       0.00000000     0.00000000               | Particle [sec]:      5.01000677E-09  E_tot;  1.0000E+07
  Y:       0.00000000     0.00000000               | Part-Ref [sec]:      0.00000000E+00  PC:     9.9869E+06
  Z:       0.00000000     0.00000000               | (Ref-Part)*Vel [m]:  0.00000000E+00  Beta:    0.998694

