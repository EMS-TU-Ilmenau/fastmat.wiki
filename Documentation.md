The general approach is to use RST, Sphinx and a nice addition called numpydoc for the documentation.

## Documenting Methods and Functions

### The Docstring Header

Each function or method should contain a docstring, which starts with a single line. This line should be phrased like a git commit message. So instead of `This is a Fourier Matrix` or `Representation of a Fourier Matrix` one should write `Carry out the FFT on vectors`

### The Docstring Body

Moreover, the body should contain the following things:
 - A more thorough explanation what the function does
 - An explanation, why and how this function should be used
 - Any mathematical or implementational tripping points

### The Docstring Footer
