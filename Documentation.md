The general approach is to use RST, Sphinx and a nice addition called numpydoc for the documentation.

## Documenting Methods and Functions

### The Docstring Header

Each function or method should contain a docstring, which starts with a single line. This line should be phrased like a git commit message. So instead of `This is a Fourier Matrix` or `Representation of a Fourier Matrix` one should write `Carry out the FFT on vectors`

### The Docstring Body

Moreover, the body should contain the following things:
 - A more thorough explanation what the function does
 - An explanation, why and how this function should be used
 - Any mathematical or implementational tripping points
 - Important notes can be marked via `.. note::` and TODOs via `.. todo::`


### The Docstring Footer

Finally the footer should contain the descriptions and datatypes of the input arguments and an explanation of the return value, which might look like
```
    Parameters
    ----------
    fmatA : fm.Matrix
        the system matrix
    arrB : np.ndarray
        the measurement vector
    numK : int
        the desired sparsity order
    Returns
    -------
    np.ndarray
        solution array
```
as was done in `fastmat/algs/OMP.py` and follows the guidelines in [1] and the references therein.

[1] https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt