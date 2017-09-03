
### **What is Multipass and What is it Good For?**

Consider the following lattice:

    A: quadrupole
    ll: line = (A, A)
    use, ll

The lattice has two elements both called **A**. These two elements, even though they have the same name, are independent.

    Tao> change ele 1 k1 0.01   ! Can modify first A element.
    Tao> change ele 2 k1 0.02   ! And can modify second A element independently.

With an ERL the beam will go through the linac section multiple times

    linac: line = (...)
    arc: line = (...)
    erl_line: line = (injector, linac, arc, linac, ...)

Here you don't want the elements of the fist **linac** in **erl_line** to be treated as separate
from the second **linac** in **erl_line** since they represent the same set of physical elements.
This is where **multipass** comes in.  Multipass is used to describe the situation where a beam
recircuates through the same physical set of elements multiple times.

Essentially the solution is to mark the **linac** line as multipass to tell Bmad that the first instance of **linac** in **erl_line**
contains the same physical elements as the second instance of **linac**:

    linac: line[multipass] = (...)

***
### **ERL Example**

The ERL starts with an injection line that feeds a linac which accelerates the beam to some energy.
The beam then transverses a return arc which reinjects the bunches into the linac.
The length of the return arc is such that, on the second pass, the beam is decelleratied giving its energy back to the RF cavities.
Finally, the decelleratied beam is steered through a dump line where, at the end, an absorber stops the beam.

Simplified lattice:

    beginning[beta_a] = 10.   ! m  a-mode beta function
    beginning[beta_b] = 10.   ! m  b-mode beta function
    beginning[p0c] = 10e6   ! eV   

    parameter[geometry] = open      ! or closed

    inj_d: drift, l = 2
    dump_d: drift, l = 1

    l_bend0: sbend, l = 0.1, angle = -pi/4
    l_bend1: sbend, l = 0.1, angle = -pi/40
    lc1: lcavity, l = 5, voltage = 90e6

    da0: drift, l = 0.5
    a_bend0: sbend, l = 0.1, angle = pi/2 + pi/40
    da1: drift, l = 2
    a_bend1: sbend, l = 0.1, angle = pi/2
    da2: drift, l = lc1[l]+2*da0[l]+2*a_bend0[l]

    a_patch: patch, flexible = T
    d_patch: patch, x_pitch = pi/4

    injector: line = (inj_d)
    linac: line[multipass] = (l_bend0, lc1, l_bend1)
    arc: line = (da0, a_bend0, da1, a_bend1, da2, a_bend1, da1, a_bend0, da0)
    dump: line = (dump_d)

    erl: line = (injector, linac, arc, a_patch, linac, d_patch, dump) 
    use, erl

    expand_lattice


* flexible patch
* Reference energy

Notes:
* Bmad does not demand that the globel position of the multipass_slaves of a multipass_lord be in
the same position in the global coordinate system.
