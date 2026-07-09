# Graphene FETD Solver

MATLAB implementation of a time-domain finite element method for nonlinear graphene, supporting SPP propagation and third-harmonic generation simulations.

## Files

- `Kerr_convergence_nonlinear.m` – Convergence test (Section 6.1 of the paper)
- `maxwell_nonlinear_graphene_spp_line.m` – SPP simulation on a straight graphene sheet (Section 6.3.1)
- `maxwell_nonlinear_graphene_THG.m` – Third-harmonic generation simulation (Section 6.4.1)

## Dependencies

These scripts are the main solvers that implement the leapfrog-Picard scheme described in the paper. They call several auxiliary functions for mesh generation and matrix assembly, which are **not included** in this repository.

To run the code, you will need the following auxiliary functions:

- `generate_P_T_triangle_fast.m` – Generate triangular mesh
- `form_mass_matrix_fast.m` – Assemble mass and curl matrices
- `form_J_matrices.m` – Assemble graphene interface coupling matrices
- `assemble_rhs_*.m` – Assemble volume source terms
- `FE_*_error_L2_norm_triangle.m` – Compute L2 errors

These functions are standard finite element routines for Maxwell's equations and can be implemented following the references in the paper (e.g., Ref. [23]). The main scripts contain detailed comments mapping each step to the corresponding equations in the paper, serving as a complete algorithmic blueprint for reproduction.


If you encounter any difficulties in reproducing the results, please feel free to contact the corresponding author for assistance.

