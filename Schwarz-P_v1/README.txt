Mesh generation using TPMS analytic functions for Schwarz-P. 

Dia_script.py: Python script to determine the required unit cell edge length for a specified internal channel diameter and isolevel of the Schwarz-P surface. 

Schwarz_P.m: MATLAB code to generate the mesh using analytic properties in the inflation region. The output is written to "to_gmsh.mat". The user is required to provide the following inputs:
to_mat: Setting to write mesh data to "to_gmsh.mat"
draw_graph: Setting to display the mesh in MATLAB
Size: TPMS cell edge length, can be in any units
ds: Finest resolution for surface traversal operations, as a fraction of the cell edge length
frac: Parameter controlling mesh resolution. The target element size is frac*ds*Size
lvl_init: Isofunction value of the surface
mesh_dir: Determines the direction in which the mesh is built: inward (0) or outward (1) from the surface

The next set of inputs control the inflation layer sizing. All lengths must be specified in the same units as used for the "Size" variable. 
l1_ht: Height of the first layer above the surface
exp_ratio: Expansion ratio or the height of a subsequent layer relative to the height of previous layer
n_layers: Number of inflation layers, if n_layers = 0 the number of layers is calculated using the parameter "BL_ht" instead
BL_ht: Minimum height of the inflation region, the fewest layers growing with "exp_ratio" to exceed this value are used, ignored if n_layers is non-zero

factor_streamwise: Parameter used during unstructured mesh generation in Gmsh for the case when "mesh_dir = 1", controls the sizing along the streamwize direction (assumed to be y) relative to the target element size

Gmsh.py: Python script to read "to_gmsh.mat" and fill in the remaining volume in the unit cell with unstructured tetrahedral elements using Gmsh. The output file is "Schwarz-P.msh". This does not require any user input.
Required Python libraries are: gmsh, scipy, numpy.

