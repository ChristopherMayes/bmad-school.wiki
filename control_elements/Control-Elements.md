Control elements are elements that control the parameters of other elements. These elements are called **groups** and **overlays**.
Overlays and groups are convenient to do such things as simulate control room "knobs". For example a power supply that powers a chain
of magnets can be simulated with a control element.


Example:

    beginning[beta_a] = 10
    beginning[beta_b] = 10

    parameter[particle] = muon
    parameter[p0c] = 1e9
    parameter[geometry] = open

    q: quadrupole, l = 1
    b: sbend, l = 1
    ll: line = (q, b)
    use, ll

    ov1: overlay = {q[k1]: a+b^2, b[g]: 0.1*a+tan(b)}, var = {a, b}
    ov2: overlay = {q[k1]: 0.7, q[x_offset]: 0.1*k1}, k1
    gr1: group = {b[e1]: 0.4*sqrt(k)}, var = {k}

Start Tao with the command

      > tao -lat lat.bmad 




Notes:
* Group and overlay elements can control other group and overlay elements.
* 