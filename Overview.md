## Program Overview

To solve the governing equations involved in this problem, the software takes the following steps.

1. Read input of relevant physical properties, geometry configuration, boundary conditions and solver settings.
2. Discretize the domain via the specified inputs.
3. Compute the coefficients for the discrete form of the governing equations.
4. Apply specified boundary conditions by recomputing coefficients for boundary cells.
5. Assemble the coefficient matrix *Ax = b*.
6. Solve the system iteratively to the desired tolerances.
7. Write output files that you may use for visualization.

## Theory Overview

Converting the governing equations from continuum form to discrete form requires several steps of derivations. The theory documentation (*theory.pdf*; raw * *.tex* form in [`2d_conv_dif/doc`](https://github.com/jtoumey/2d_conv_dif/tree/master/doc)) includes much more detail. The general process, however, is as follows.

1. Integrate the governing equations over a discrete control volume.
2. Apply Gauss's Divergence theorem to convert volume integrals to surface integrals.
3. Approximate face fluxes via the central difference scheme (CDS) for diffusive terms and the upwind difference scheme (UDS) for convective terms.
4. Re-arrange as a system of equations *Ax = b*.

