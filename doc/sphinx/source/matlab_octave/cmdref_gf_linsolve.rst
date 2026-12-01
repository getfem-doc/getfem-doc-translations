.. Automatically generated file, do not edit it.
.. If some modification are necessary, please modify
.. the corresponding C++ source or the python program extract_doc.

.. include:: ../replaces.txt

gf_linsolve
-------------------------------------------

**Synopsis**

::

  X = gf_linsolve('gmres', spmat M, vec b[, int restart][, precond P][,'noisy'][,'res', r][,'maxiter', n])
  X = gf_linsolve('cg', spmat M, vec b [, precond P][,'noisy'][,'res', r][,'maxiter', n])
  X = gf_linsolve('bicgstab', spmat M, vec b [, precond P][,'noisy'][,'res', r][,'maxiter', n])
  {U, cond} = gf_linsolve('lu', spmat M, vec b)
  {U, cond} = gf_linsolve('superlu', spmat M, vec b)
  {U, cond} = gf_linsolve('mumps', spmat M, vec b, ... ['sym'])
  {lambda, PHI} = gf_linsolve('eigsh', spmat K[, spmat M][, int nev[, scalar sigma]])

**Description :**


  Various linear system solvers.


**Command list :**



  ``X = gf_linsolve('gmres', spmat M, vec b[, int restart][, precond P][,'noisy'][,'res', r][,'maxiter', n])``

    Solve `M.X = b` with the generalized minimum residuals method.
    
    Optionally using `P` as preconditioner. The default value of the
    restart parameter is 50.


  ``X = gf_linsolve('cg', spmat M, vec b [, precond P][,'noisy'][,'res', r][,'maxiter', n])``

    Solve `M.X = b` with the conjugated gradient method.
    
    Optionally using `P` as preconditioner.


  ``X = gf_linsolve('bicgstab', spmat M, vec b [, precond P][,'noisy'][,'res', r][,'maxiter', n])``

    Solve `M.X = b` with the bi-conjugated gradient stabilized method.
    
    Optionally using `P` as a preconditioner.


  ``{U, cond} = gf_linsolve('lu', spmat M, vec b)``

    Alias for gf_linsolve('superlu',...)


  ``{U, cond} = gf_linsolve('superlu', spmat M, vec b)``

    Solve `M.U = b` apply the SuperLU solver (sparse LU factorization).
    
    The condition number estimate `cond` is returned with the solution `U`.


  ``{U, cond} = gf_linsolve('mumps', spmat M, vec b, ... ['sym'])``

    Solve `M.U = b` using the MUMPS solver.
    
    The right hand side `b` can optionally by a matrix with several columns
    in order to solve multiple right hand sides at once.
    
    If the option `sym` is provided, the symmetric version of the MUMPS
    solver will be used.


  ``{lambda, PHI} = gf_linsolve('eigsh', spmat K[, spmat M][, int nev[, scalar sigma]])``

    The `nev` eigenvalues (6 by default) nearest to `sigma` (0 by
    default) of `K.phi = lambda M.phi`, and their modes, by ARPACK-ng.
    
    `K` should be symmetric and `M` symmetric positive semi-definite
    (`M` omitted: the identity). The eigenvalues `lambda` are
    ascending, the modes are the rows of `PHI` (nev x n), M-orthonormal.
    The implicitly restarted Lanczos method of ARPACK in shift-invert
    mode, `K - sigma M` factorized by MUMPS or SuperLU (the same method
    and defaults as scipy.sparse.linalg.eigsh). Needs `nev < n`.
    Available when GetFEM is built with ARPACK-ng.

