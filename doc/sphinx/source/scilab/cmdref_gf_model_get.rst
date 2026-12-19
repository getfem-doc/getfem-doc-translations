.. Automatically generated file, do not edit it.
.. If some modification are necessary, please modify
.. the corresponding C++ source or the python program extract_doc.

.. include:: ../replaces.txt

gf_model_get
-------------------------------------------

**Synopsis**

::

  b = gf_model_get(model M, 'is_complex')
  T = gf_model_get(model M, 'nbdof')
  dt = gf_model_get(model M, 'get time step')
  t = gf_model_get(model M, 'get time')
  T = gf_model_get(model M, 'tangent_matrix')
  gf_model_get(model M, 'rhs')
  gf_model_get(model M, 'brick term rhs', int ind_brick[, int ind_term, int sym])
  z = gf_model_get(model M, 'memsize')
  gf_model_get(model M, 'variable list')
  gf_model_get(model M, 'brick list')
  gf_model_get(model M, 'list residuals')
  V = gf_model_get(model M, 'variable', string name)
  V = gf_model_get(model M, 'interpolation', string expr, {mesh_fem mf | mesh_imd mimd | vec pts,  mesh m}[, int region[, int extrapolation[, int rg_source]]])
  V = gf_model_get(model M, 'local_projection', mesh_im mim, string expr, mesh_fem mf[, int region])
  mf = gf_model_get(model M, 'mesh fem of variable', string name)
  name = gf_model_get(model M, 'mult varname Dirichlet', int ind_brick)
  I = gf_model_get(model M, 'interval of variable', string varname)
  V = gf_model_get(model M, 'from variables'[, bool with_internal])
  gf_model_get(model M, 'assembly'[, string option])
  {nbit, converged, info, history} = gf_model_get(model M, 'solve'[, ...])
  gf_model_get(model M, 'test tangent matrix'[, scalar EPS[, int NB[, scalar scale]]])
  gf_model_get(model M, 'test tangent matrix term', string varname1, string varname2[, scalar EPS[, int NB[, scalar scale]]])
  expr = gf_model_get(model M, 'Neumann term', string varname, int region)
  V = gf_model_get(model M, 'compute isotropic linearized Von Mises or Tresca', string varname, string dataname_lambda, string dataname_mu, mesh_fem mf_vm[, string version])
  V = gf_model_get(model M, 'compute isotropic linearized Von Mises pstrain', string varname, string data_E, string data_nu, mesh_fem mf_vm)
  V = gf_model_get(model M, 'compute isotropic linearized Von Mises pstress', string varname, string data_E, string data_nu, mesh_fem mf_vm)
  V = gf_model_get(model M, 'compute Von Mises or Tresca', string varname, string lawname, string dataname, mesh_fem mf_vm[, string version])
  V = gf_model_get(model M, 'compute finite strain elasticity Von Mises',  string lawname, string varname, string params, mesh_fem mf_vm[, int region])
  V = gf_model_get(model M, 'compute second Piola Kirchhoff tensor', string varname, string lawname, string dataname, mesh_fem mf_sigma)
  gf_model_get(model M, 'small strain elastoplasticity next iter', mesh_im mim,  string lawname, string unknowns_type [, string varnames, ...] [, string params, ...] [, string theta = '1' [, string dt = 'timestep']] [, int region = -1])
  V = gf_model_get(model M, 'small strain elastoplasticity Von Mises', mesh_im mim, mesh_fem mf_vm, string lawname, string unknowns_type [, string varnames, ...] [, string params, ...] [, string theta = '1' [, string dt = 'timestep']] [, int region])
  gf_model_get(model M, 'finite strain elastoplasticity next iter', mesh_im mim, string lawname, string unknowns_type, [, string varnames, ...] [, string params, ...] [, int region = -1])
  V = gf_model_get(model M, 'compute finite strain elastoplasticity Von Mises', mesh_im mim, mesh_fem mf_vm, string lawname, string unknowns_type, [, string varnames, ...] [, string params, ...] [, int region = -1])
  V = gf_model_get(model M, 'sliding data group name of large sliding contact brick', int indbrick)
  V = gf_model_get(model M, 'displacement group name of large sliding contact brick', int indbrick)
  V = gf_model_get(model M, 'transformation name of large sliding contact brick', int indbrick)
  V = gf_model_get(model M, 'sliding data group name of Nitsche large sliding contact brick', int indbrick)
  V = gf_model_get(model M, 'displacement group name of Nitsche large sliding contact brick', int indbrick)
  V = gf_model_get(model M, 'transformation name of Nitsche large sliding contact brick', int indbrick)
  M = gf_model_get(model M, 'matrix term', int ind_brick, int ind_term)
  s = gf_model_get(model M, 'char')
  gf_model_get(model M, 'display')

**Description :**


  Get information from a model object.


**Command list :**



  ``b = gf_model_get(model M, 'is_complex')``

    Return 0 is the model is real, 1 if it is complex.


  ``T = gf_model_get(model M, 'nbdof')``

    Return the total number of degrees of freedom of the model.


  ``dt = gf_model_get(model M, 'get time step')``

    Gives the value of the time step. 


  ``t = gf_model_get(model M, 'get time')``

    Give the value of the data <literal>t</literal> corresponding to the current time.


  ``T = gf_model_get(model M, 'tangent_matrix')``

    Return the tangent matrix stored in the model .


  ``gf_model_get(model M, 'rhs')``

    Return the right hand side of the tangent problem.


  ``gf_model_get(model M, 'brick term rhs', int ind_brick[, int ind_term, int sym])``

    Gives the access to the part of the right hand side of a term
    of a particular nonlinear brick. An assembly of the rhs has to be
    done first. <literal>ind_brick</literal> is the brick index. <literal>ind_term</literal> is the index
    of the term inside the brick (default value :
    1). <literal>sym</literal> is to access to the second
    right hand side of for symmetric terms acting on two different
    variables (default is 0).


  ``z = gf_model_get(model M, 'memsize')``

    Return a rough approximation of the amount of memory (in bytes) used by
    the model.


  ``gf_model_get(model M, 'variable list')``

    print to the output the list of variables and constants of the model.


  ``gf_model_get(model M, 'brick list')``

    print to the output the list of bricks of the model.


  ``gf_model_get(model M, 'list residuals')``

    print to the output the residuals corresponding to all terms
    included in the model.


  ``V = gf_model_get(model M, 'variable', string name)``

    Gives the value of a variable or data. 


  ``V = gf_model_get(model M, 'interpolation', string expr, {mesh_fem mf | mesh_imd mimd | vec pts,  mesh m}[, int region[, int extrapolation[, int rg_source]]])``

    Interpolate a certain expression with respect to the mesh_fem <literal>mf</literal>
    or the mesh_im_data <literal>mimd</literal> or the set of points <literal>pts</literal> on mesh <literal>m</literal>.
    The expression has to be valid according to the high-level generic
    assembly language possibly including references to the variables
    and data of the model.
    
    The options <literal>extrapolation</literal> and <literal>rg_source</literal> are specific to
    interpolations with respect to a set of points <literal>pts</literal>. 


  ``V = gf_model_get(model M, 'local_projection', mesh_im mim, string expr, mesh_fem mf[, int region])``

    Make an elementwise L2 projection of an expression with respect
    to the mesh_fem <literal>mf</literal>. This mesh_fem has to be
    a discontinuous one.
    The expression has to be valid according to the high-level generic
    assembly language possibly including references to the variables
    and data of the model. 


  ``mf = gf_model_get(model M, 'mesh fem of variable', string name)``

    Gives access to the <literal>mesh_fem</literal> of a variable or data.


  ``name = gf_model_get(model M, 'mult varname Dirichlet', int ind_brick)``

    Gives the name of the multiplier variable for a Dirichlet brick.
    If the brick is not a Dirichlet condition with multiplier brick,
    this function has an undefined behavior


  ``I = gf_model_get(model M, 'interval of variable', string varname)``

    Gives the interval of the variable <literal>varname</literal> in the linear system of
    the model.


  ``V = gf_model_get(model M, 'from variables'[, bool with_internal])``

    Return the vector of all the degrees of freedom of the model consisting
    of the concatenation of the variables of the model (useful
    to solve your problem with you own solver).


  ``gf_model_get(model M, 'assembly'[, string option])``

    Assembly of the tangent system taking into account the terms
    from all bricks. <literal>option</literal>, if specified, should be 'build_all',
    'build_rhs', 'build_matrix', 'build_rhs_with_internal',
    'build_matrix_condensed', 'build_all_condensed'.
    The default is to build the whole tangent linear system (matrix and rhs).
    This function is useful to solve your problem with you own solver.


  ``{nbit, converged, info, history} = gf_model_get(model M, 'solve'[, ...])``

    Run the getfem solver. For a real model, it is by default Newton's
    method with a scaled residual norm (full Newton steps with a watchdog,
    then damped Newton methods if needed, see the options 'rtol' to
    'methods' and the user documentation, section on the model solvers).
    With the options 'max_res', 'diverged_res', 'lsearch' or the line search
    ones, or for a complex model, it is Newton's method with a line search
    (the default solver before GetFEM 6.0; 'lsearch', 'default' selects it
    with its default line search).
    
    Note that you should be able to use your own solver if you want
    (it is possible to obtain the tangent matrix and its right hand
    side with the gf_model_get(model M, 'tangent matrix') etc.).
    
    Various options can be specified:
    
    - 'noisy' or 'very_noisy'
       the solver will display some information showing the progress
       (residual values etc.).
    - 'max_iter', int NIT
       set the maximum iterations numbers.
    - 'max_res', @float RES
       set the target residual value (Newton's method with a line search).
    - 'diverged_res', @float RES
       set the threshold value of the residual beyond which the iterative
       method is considered to diverge (default is 1e200; Newton's method
       with a line search).
    - 'lsolver', string SOLVER_NAME
       select explicitely the solver used for the linear systems (the
       default value is 'auto', which lets getfem choose itself).
       Possible values are 'superlu', 'mumps' (if supported),
       'cg/ildlt', 'gmres/ilu' and 'gmres/ilut'.
    - 'lsearch', string LINE_SEARCH_NAME
       select explicitely the line search method used for the linear systems (the
       default value is 'default').
       Possible values are 'simplest', 'systematic', 'quadratic' or 'basic'.
    - 'rtol', scalar RTOL
       the relative tolerance of Newton's method with a scaled residual
       norm (see the user documentation, section on the model solvers): the solve converges when <latex style="text"><![CDATA[\|R\|_D \le
       RTOL\, \|R_0\|_D]]></latex>, the residual norm scaled by the diagonal of the
       tangent matrix (default 1e-8). It does not depend on the units of
       the variables. For real models.
    - 'atol', scalar ATOL
       the same solver; it also converges when <latex style="text"><![CDATA[\|R\| \le]]></latex> ATOL
       (default 0: no absolute test).
    - 'methods', string METHODS
       the same solver; the methods tried in turn, each one from the
       initial values, separated by commas, among 'newton' (full Newton
       steps), 'nleq_err' and 'nleq_res' (damped Newton methods of
       Deuflhard, error and residual oriented). Default
       'newton,nleq_err,nleq_res'. <literal>max_iter</literal> is then a cap on the linear
       solves of all the methods (default 1000).
    - 'history'
       also return the history of the nonlinear solve: an array of one row
       per accepted step (of all the methods for the scaled solver), with
       the columns: the method (0: Newton with a line search, 1: Newton with
       step control, 2: full Newton, 3: NLEQ-ERR, 4: NLEQ-RES), the residual
       <latex style="text"><![CDATA[\|R\|]]></latex> (2-norm) after the step, the scaled residual
       <latex style="text"><![CDATA[\|R\|_D]]></latex> (scaled solver, -1 otherwise), <latex style="text"><![CDATA[\|dx\|]]></latex> of the
       Newton direction, the fraction of it taken (line search, damping),
       the load factor (step control, 1 otherwise), the evaluations of the
       residual and the linear solves in the step. Empty for a linear
       problem; <literal>info</literal> is then returned too (empty for the standard solver).
    
      Return the number of iterations (with the scaled solver: of linear
      solves), whether the solver converged, when one of the options 'rtol',
      'atol', 'methods' or 'history' is given a message (and the history if
      asked): with the scaled solver why it did not converge, or a remark on
      a converged solve (for instance a convergence at the rounding level),
      empty otherwise. For a linear problem, <literal>converged</literal> is 0
      when the linear solver failed: singular matrix detected by the solver
      (zero pivot), or computed solution whose normwise backward error
      <latex style="text"><![CDATA[\|K U - F\| / (\|K\| \|U\| + \|F\|)]]></latex>
      exceeds max(<literal>max_res</literal>, 1e-8) (for instance
      a solver leaving a zero solution). On a singular but compatible
      system, a solution may be found while <literal>converged</literal> is 0: it is then not
      unique. A numerically singular or very ill-conditioned matrix is not
      always detected, since the backward error of a stable direct solver
      remains small: check <latex style="text"><![CDATA[\|K U - F\| / \|F\|]]></latex> if needed.
    
      Note that it is possible to disable some variables
      (see gf_model_set(model M, 'disable variable') ) in order to
      solve the problem only with respect to a subset of variables (the
      disabled variables are then considered as data) for instance to
      replace the global Newton strategy with a fixed point one.


  ``gf_model_get(model M, 'test tangent matrix'[, scalar EPS[, int NB[, scalar scale]]])``

    Test the consistency of the tangent matrix in some random positions
    and random directions (useful to test newly created bricks).
    <literal>EPS</literal> is the value of the small parameter for the finite difference
    computation of the derivative is the random direction (default is 1E-6).
    <literal>NN</literal> is the number of tests (default is 100). <literal>scale</literal> is a parameter
    for the random position (default is 1, 0 is an acceptable value) around
    the current position.
    Each dof of the random position is chosen in the range
    [current-scale, current+scale].


  ``gf_model_get(model M, 'test tangent matrix term', string varname1, string varname2[, scalar EPS[, int NB[, scalar scale]]])``

    Test the consistency of a part of the tangent matrix in some
    random positions and random directions
    (useful to test newly created bricks).
    The increment is only made on variable <literal>varname2</literal> and tested on the
    part of the residual corresponding to <literal>varname1</literal>. This means that
    only the term (<literal>varname1</literal>, <literal>varname2</literal>) of the tangent matrix is tested.
    <literal>EPS</literal> is the value of the small parameter for the finite difference
    computation of the derivative is the random direction (default is 1E-6).
    <literal>NN</literal> is the number of tests (default is 100). <literal>scale</literal> is a parameter
    for the random position (default is 1, 0 is an acceptable value)
    around the current position.
    Each dof of the random position is chosen in the range
    [current-scale, current+scale].


  ``expr = gf_model_get(model M, 'Neumann term', string varname, int region)``

    Gives the assembly string corresponding to the Neumann term of
    the fem variable <literal>varname</literal> on <literal>region</literal>. It is deduced from the
    assembly string declared by the model bricks.
    <literal>region</literal> should be the index of a boundary region
    on the mesh where <literal>varname</literal> is defined. Care to call this function
    only after all the volumic bricks have been declared.
    Complains, if a brick omit to declare an assembly string.


  ``V = gf_model_get(model M, 'compute isotropic linearized Von Mises or Tresca', string varname, string dataname_lambda, string dataname_mu, mesh_fem mf_vm[, string version])``

    Compute the Von-Mises stress or the Tresca stress of a field (only
    valid for isotropic linearized elasticity in 3D). <literal>version</literal> should
    be  'Von_Mises' or 'Tresca' ('Von_Mises' is the default).
    Parametrized by Lame coefficients.


  ``V = gf_model_get(model M, 'compute isotropic linearized Von Mises pstrain', string varname, string data_E, string data_nu, mesh_fem mf_vm)``

    Compute the Von-Mises stress  of a displacement field for isotropic
    linearized elasticity in 3D or in 2D with plane strain assumption.
    Parametrized by Young's modulus and Poisson ratio.


  ``V = gf_model_get(model M, 'compute isotropic linearized Von Mises pstress', string varname, string data_E, string data_nu, mesh_fem mf_vm)``

    Compute the Von-Mises stress  of a displacement field for isotropic
    linearized elasticity in 3D or in 2D with plane stress assumption.
    Parametrized by Young's modulus and Poisson ratio.


  ``V = gf_model_get(model M, 'compute Von Mises or Tresca', string varname, string lawname, string dataname, mesh_fem mf_vm[, string version])``

    Compute on <literal>mf_vm</literal> the Von-Mises stress or the Tresca stress of a field
    for nonlinear elasticity in 3D. <literal>lawname</literal> is the constitutive law which
    could be 'SaintVenant Kirchhoff', 'Mooney Rivlin', 'neo Hookean' or
    'Ciarlet Geymonat'.
    <literal>dataname</literal> is a vector of parameters for the constitutive law. Its length
    depends on the law. It could be a short vector of constant values or a
    vector field described on a finite element method for variable coefficients.
    <literal>version</literal> should be  'Von_Mises' or 'Tresca' ('Von_Mises' is the default).


  ``V = gf_model_get(model M, 'compute finite strain elasticity Von Mises',  string lawname, string varname, string params, mesh_fem mf_vm[, int region])``

    Compute on <literal>mf_vm</literal> the Von-Mises stress of a field <literal>varname</literal>
    for nonlinear elasticity in 3D. <literal>lawname</literal> is the constitutive law which
    should be a valid name. <literal>params</literal> are the parameters law. It could be
    a short vector of constant values or may depend on data or variables
    of the model.
    Uses the high-level generic assembly.


  ``V = gf_model_get(model M, 'compute second Piola Kirchhoff tensor', string varname, string lawname, string dataname, mesh_fem mf_sigma)``

    Compute on <literal>mf_sigma</literal> the second Piola Kirchhoff stress tensor of a field
    for nonlinear elasticity in 3D. <literal>lawname</literal> is the constitutive law which
    could be 'SaintVenant Kirchhoff', 'Mooney Rivlin', 'neo Hookean' or
    'Ciarlet Geymonat'.
    <literal>dataname</literal> is a vector of parameters for the constitutive law. Its length
    depends on the law. It could be a short vector of constant values or a
    vector field described on a finite element method for variable
    coefficients.


  ``gf_model_get(model M, 'small strain elastoplasticity next iter', mesh_im mim,  string lawname, string unknowns_type [, string varnames, ...] [, string params, ...] [, string theta = '1' [, string dt = 'timestep']] [, int region = -1])``

    Function that allows to pass from a time step to another for the
    small strain plastic brick. The parameters have to be exactly the
    same than the one of <literal>add_small_strain_elastoplasticity_brick</literal>,
    so see the documentation of this function for the explanations.
    Basically, this brick computes the plastic strain
    and the plastic multiplier and stores them for the next step.
    Additionaly, it copies the computed displacement to the data
    that stores the displacement of the previous time step (typically
    'u' to 'Previous_u'). It has to be called before any use of
    <literal>compute_small_strain_elastoplasticity_Von_Mises</literal>.


  ``V = gf_model_get(model M, 'small strain elastoplasticity Von Mises', mesh_im mim, mesh_fem mf_vm, string lawname, string unknowns_type [, string varnames, ...] [, string params, ...] [, string theta = '1' [, string dt = 'timestep']] [, int region])``

    This function computes the Von Mises stress field with respect to
    a small strain elastoplasticity term, approximated on <literal>mf_vm</literal>,
    and stores the result into <literal>VM</literal>.  All other parameters have to be
    exactly the same as for <literal>add_small_strain_elastoplasticity_brick</literal>.
    Remember that <literal>small_strain_elastoplasticity_next_iter</literal> has to be called
    before any call of this function.


  ``gf_model_get(model M, 'finite strain elastoplasticity next iter', mesh_im mim, string lawname, string unknowns_type, [, string varnames, ...] [, string params, ...] [, int region = -1])``

    Function that allows to pass from a time step to another for the
    finite strain plastic brick. The parameters have to be exactly the
    same than the one of <literal>add_finite_strain_elastoplasticity_brick</literal>,
    so see the documentation of this function for the explanations.
    Basically, this brick computes the plastic strain
    and the plastic multiplier and stores them for the next step.
    For the Simo-Miehe law which is currently the only one implemented,
    this function updates the state variables defined in the last two
    entries of <literal>varnames</literal>, and resets the plastic multiplier field given
    as the second entry of <literal>varnames</literal>.


  ``V = gf_model_get(model M, 'compute finite strain elastoplasticity Von Mises', mesh_im mim, mesh_fem mf_vm, string lawname, string unknowns_type, [, string varnames, ...] [, string params, ...] [, int region = -1])``

    Compute on <literal>mf_vm</literal> the Von-Mises or the Tresca stress of a field for
    plasticity and return it into the vector V. The first input parameters
    ar as in the function 'finite strain elastoplasticity next iter'.


  ``V = gf_model_get(model M, 'sliding data group name of large sliding contact brick', int indbrick)``

    Gives the name of the group of variables corresponding to the
    sliding data for an existing large sliding contact brick.


  ``V = gf_model_get(model M, 'displacement group name of large sliding contact brick', int indbrick)``

    Gives the name of the group of variables corresponding to the
    sliding data for an existing large sliding contact brick.


  ``V = gf_model_get(model M, 'transformation name of large sliding contact brick', int indbrick)``

    Gives the name of the group of variables corresponding to the
    sliding data for an existing large sliding contact brick.


  ``V = gf_model_get(model M, 'sliding data group name of Nitsche large sliding contact brick', int indbrick)``

    Gives the name of the group of variables corresponding to the
    sliding data for an existing large sliding contact brick.


  ``V = gf_model_get(model M, 'displacement group name of Nitsche large sliding contact brick', int indbrick)``

    Gives the name of the group of variables corresponding to the
    sliding data for an existing large sliding contact brick.


  ``V = gf_model_get(model M, 'transformation name of Nitsche large sliding contact brick', int indbrick)``

    Gives the name of the group of variables corresponding to the
    sliding data for an existing large sliding contact brick.


  ``M = gf_model_get(model M, 'matrix term', int ind_brick, int ind_term)``

    Gives the matrix term ind_term of the brick ind_brick if it exists


  ``s = gf_model_get(model M, 'char')``

    Output a (unique) string representation of the model.
    
    This can be used to perform comparisons between two
    different model objects.
    This function is to be completed.


  ``gf_model_get(model M, 'display')``

    displays a short summary for a model object.

