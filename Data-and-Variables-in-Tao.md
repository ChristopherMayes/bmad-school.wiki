In order to optimize, you must tell Tao what quantities that you want to calculate that will contribute to the merit function. The basic structure has several: d2_data, which contains d1_data, which contains individual datums. You input these in the tao.init file as:

    &tao_d2_data
        d2_data%name = 'twiss'
        n_d1_data = 1
    /
    &tao_d1_data
        ix_d1_data = 1
        d1_data%name = 'end'
        datum( 1) =  'beta.a'     '' '' 'END'   'target'  12.5   1e1
        datum( 2) =  'alpha.a'    '' '' 'END'   'target'  -1  1e2
        ...
    / 




