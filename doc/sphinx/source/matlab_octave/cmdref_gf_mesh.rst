.. Automatically generated file, do not edit it.
.. If some modification are necessary, please modify
.. the corresponding C++ source or the python program extract_doc.

.. include:: ../replaces.txt

gf_mesh
-------------------------------------------

**Synopsis**

::

  M = gf_mesh('empty', int dim)
  M = gf_mesh('cartesian', vec X[, vec Y[, vec Z,..]])
  M = gf_mesh('pyramidal', vec X[, vec Y[, vec Z,..]])
  M = gf_mesh('cartesian Q1', vec X, vec Y[, vec Z,..])
  M = gf_mesh('triangles grid', vec X, vec Y)
  M = gf_mesh('regular simplices', vec X[, vec Y[, vec Z,...]]['degree', int k]['noised'])
  M = gf_mesh('curved', mesh m, vec F)
  M = gf_mesh('prismatic', mesh m, int nl[, int degree])
  M = gf_mesh('pt2D', mat P, imat T[, int n])
  M = gf_mesh('ptND', mat P, imat T)
  M = gf_mesh('load', string filename)
  M = gf_mesh('from string', string s)
  M = gf_mesh('import', string format, string filename)
  M = gf_mesh('faces', mesh m2[, imat CVFIDs])
  M = gf_mesh('clone', mesh m2)
  M = gf_mesh('parallelepipeds', mesh m2)
  M = gf_mesh('quadrangles', mesh m2[, scalar qmin = 0.4])
  M = gf_mesh('generate', mesher_object mo, scalar h[, int K = 1[, mat vertices[, mat size_points, vec sizes[, scalar growth = 1.3]]]])
  M = gf_mesh('generate surface', mesher_object mo, scalar h[, int K = 1[, mat vertices[, mat size_points, vec sizes[, scalar growth = 1.3]]]])

**Description :**


General constructor for mesh objects.

  This object is able to store any element in any dimension even if you mix
  elements with different dimensions.

  Note that for recent (> 6.0) versions of matlab, you should
  replace the calls to 'gf_mesh' with 'gfMesh' (this will instruct Matlab to
  consider the getfem mesh as a regular matlab object that can be
  manipulated with get() and set() methods).


**Command list :**



  ``M = gf_mesh('empty', int dim)``

    Create a new empty mesh.


  ``M = gf_mesh('cartesian', vec X[, vec Y[, vec Z,..]])``

    Build quickly a regular mesh of quadrangles, cubes, etc.


  ``M = gf_mesh('pyramidal', vec X[, vec Y[, vec Z,..]])``

    Build quickly a regular mesh of pyramids, etc.


  ``M = gf_mesh('cartesian Q1', vec X, vec Y[, vec Z,..])``

    Build quickly a regular mesh of quadrangles, cubes, etc. with
    Q1 elements.


  ``M = gf_mesh('triangles grid', vec X, vec Y)``

    Build quickly a regular mesh of triangles.
    
    This is a very limited and somehow deprecated function (See also
    ``gf_mesh('ptND')``, ``gf_mesh('regular simplices')`` and
    ``gf_mesh('cartesian')``).


  ``M = gf_mesh('regular simplices', vec X[, vec Y[, vec Z,...]]['degree', int k]['noised'])``

    Mesh a n-dimensional parallelepiped with simplices (triangles,
    tetrahedrons etc) .
    
    The optional degree may be used to build meshes with non linear
    geometric transformations.


  ``M = gf_mesh('curved', mesh m, vec F)``

    Build a curved (n+1)-dimensions mesh from a n-dimensions mesh `m`.
    
    The points of the new mesh have one additional coordinate, given by
    the vector `F`. This can be used to obtain meshes for shells. `m` may
    be a mesh_fem object, in that case its linked mesh will be used.


  ``M = gf_mesh('prismatic', mesh m, int nl[, int degree])``

    Extrude a prismatic mesh `M` from a mesh `m`.
    
    In the additional dimension there are `nl` layers of elements
    distributed from ``0`` to ``1``.
    If the optional parameter `degree` is provided with a value greater
    than the default value of ``1``, a non-linear transformation of
    corresponding degree is considered in the extrusion direction.


  ``M = gf_mesh('pt2D', mat P, imat T[, int n])``

    Build a mesh from a 2D triangulation.
    
    Each column of `P` contains a point coordinate, and each column of `T`
    contains the point indices of a triangle. `n` is optional and is a
    zone number. If `n` is specified then only the zone number `n` is
    converted (in that case, `T` is expected to have 4 rows, the fourth
    containing these zone numbers).
    
    Can be used to Convert a "pdetool" triangulation exported in
    variables P and T into a GETFEM mesh.


  ``M = gf_mesh('ptND', mat P, imat T)``

    Build a mesh from a n-dimensional "triangulation".
    
    Similar function to 'pt2D', for building simplexes meshes from a
    triangulation given in `T`, and a list of points given in `P`. The
    dimension of the mesh will be the number of rows of `P`, and the
    dimension of the simplexes will be the number of rows of `T`.


  ``M = gf_mesh('load', string filename)``

    Load a mesh from a GetFEM ascii mesh file.
    
    See also ``gf_mesh_get(mesh M, 'save', string filename)``.


  ``M = gf_mesh('from string', string s)``

    Load a mesh from a string description.
    
    For example, a string returned by ``gf_mesh_get(mesh M, 'char')``.


  ``M = gf_mesh('import', string format, string filename)``

    Import a mesh from the file `filename`.
    
    `format` may be:
    
    - 'gmsh' for a mesh created with `Gmsh`. The points are kept as in
      the file (3D) and the nodes are not merged: for a planar mesh,
      ``M.transform([[1,0,0],[0,1,0]])`` gives a 2D mesh.
    - 'gmsh_with_lower_dim_elt' for a mesh created with `Gmsh` and including elements of lower dimension than the mesh
    - 'gid' for a mesh created with `GiD`
    - 'cdb' for a mesh created with `ANSYS`
    - 'am_fmt' for a mesh created with `EMC2`
    - 'structured' for a structured cartesian mesh.
      In this case `filename` is a string describing the mesh
      e.g. "GT='GT_QK(2,2)';ORG=[0,0];SIZES=[1,1];NSUBDIV=[5,10]"
    - 'structured_ball' for a structured mesh of a circular disc or a sphere.
      In this case `filename` is a string describing the mesh
      "GT='GT_QK(2,2)';ORG=[0,0];SIZES=[4];NSUBDIV=[3,4];SYMMETRIES=1"
      The number of symmetries divides a circle into a half (1) or quarter
      of circle (2). Similarly a sphere can be divided with up to 3 symmetry
      planes.
    - 'structured_ball_shell' for a structured mesh of a ball shell (a
      ring in 2D), e.g. "GT='GT_QK(2,2)';ORG=[0,0];SIZES=[4,1];NSUBDIV=[3,2]"
      with SIZES the outer radius and the thickness and NSUBDIV the
      circumferential and radial subdivisions (SYMMETRIES as for
      'structured_ball'). With an ORG of dimension dim(GT)+1, the sphere
      (or circle) itself is meshed with elements of dimension dim(GT), for
      shells for instance, e.g.
      "GT='GT_QK(2,2)';ORG=[0,0,0];SIZES=[4];NSUBDIV=[3];SYMMETRIES=2"


  ``M = gf_mesh('faces', mesh m2[, imat CVFIDs])``

    Create the mesh of faces of `m2`: one element per face listed in
    `CVFIDs` (a two-rows matrix: convex #ids, face numbers), by default
    the outer faces of `m2`. Each element has the nodes of its face and the
    geometric transformation of the face (of the same degree as that of
    its convex: the faces of a curved mesh are curved), in the space of
    `m2`; the points are shared. The elements are numbered in the order of
    `CVFIDs` (for instance, the boundary of a 3D mesh as a surface mesh).


  ``M = gf_mesh('clone', mesh m2)``

    Create a copy of a mesh.


  ``M = gf_mesh('parallelepipeds', mesh m2)``

    Create a mesh of quadrilaterals (2D) or hexahedra (3D) by splitting each
    simplex of `m2` (a mesh of triangles or tetrahedra, possibly curved)
    into parallelepipeds, one per vertex: the cell of a vertex has for
    vertices the centers of gravity of the faces (of all dimensions) of the
    simplex containing it. The geometric transformations are GT_QK of the
    degree of those of `m2`, whose curved boundary is then followed. The
    regions of `m2` are transferred. With the meshes of
    ``gf_mesh('generate')``, any domain can thus be meshed with
    quadrilaterals or hexahedra (of fair, not optimal, shape: angles of
    about 120 degrees at the centers of gravity).


  ``M = gf_mesh('quadrangles', mesh m2[, scalar qmin = 0.4])``

    Create a mesh of quadrilaterals from a mesh `m2` of triangles (possibly
    curved): the pairs of adjacent triangles making a convex quadrilateral
    of quality at least `qmin` (1 - the largest deviation of its angles
    from the right angle, relative to it) are recombined, the best first,
    then each quadrilateral is split into four and each remaining triangle
    into three. The quadrilaterals are about half the size of the triangles
    (mesh with twice the size wanted); they follow a curved boundary of
    `m2`, but the new nodes on a straight boundary of a curved domain are
    on the chords (project them on the domain). The regions of `m2` are
    transferred (two triangles are recombined only if they are in the same
    regions and their common edge is in no region).


  ``M = gf_mesh('generate', mesher_object mo, scalar h[, int K = 1[, mat vertices[, mat size_points, vec sizes[, scalar growth = 1.3]]]])``

    Call the experimental mesher of GetFEM on the geometry represented
    by `mo`. Please control the conformity of the produced mesh. You can
    help the mesher by adding a priori vertices in the array `vertices`
    which should be of size ``n x m`` where ``n`` n is the dimension of
    the mesh and ``m`` the number of points (possibly none). `h` is
    approximate diameter of the elements. `K` is the degree of the mesh
    (>1 for curved boundaries). Local sizes may be given at points: the
    columns of `size_points` (``n x p``), of sizes `sizes` (``p`` values,
    smaller than `h`); the size of the elements at a point is then
    min(h, s + (growth - 1) d) over the sizes s given, d being the distance
    to the points of size s (`growth`: the rate at which the elements grow
    away from them). Local sizes are given on parts of the domain (an edge,
    a face, a region) by points sampled on them, about s apart.
    The mesher will try to optimize the quality of the elements. This
    operation may be time consuming. Note that if the mesh generation fails,
    because of some random procedure used, it can be run again since it will
    not give necessarily the same result due to random procedures used.
    The messages send to the console by the mesh generation can be
    deactivated using `gf_util('trace level', 2)`. More information
    can be obtained by `gf_util('trace level', 4)`. See ``gf_mesher_object``
    to manipulate geometric primitives in order to describe the geometry.


  ``M = gf_mesh('generate surface', mesher_object mo, scalar h[, int K = 1[, mat vertices[, mat size_points, vec sizes[, scalar growth = 1.3]]]])``

    Mesh of the boundary only of the geometry represented by `mo`, with the
    experimental mesher of GetFEM (the arguments are the ones of
    ``gf_mesh('generate')``): triangles in 3D (segments in 2D), curved
    for `K` > 1. The boundary is sampled with the size `h` (its edges and
    corners first, in 3D), the volume is meshed with elements growing away
    from it, and the outer faces of this mesh are kept and improved (edge
    flips and smoothing on the boundary). Faster than meshing the volume
    with the size `h` when `h` is small, the surface mesh is closed (each
    edge in two triangles) and conforming at the sharp edges.

