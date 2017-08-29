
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

Here you don't want the elements of the fist **linac** in **erl_line** to be treated as separate from the second **linac** in **erl_line**.
This is where **multipass** comes in. 
Multipass is used to describe the situation where a beam recircuates through the same set of elements multiple times.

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




