This 2D example demonstrates basic work with the code, especially how to configure basic input parameters, run optimization and display results. For simplicity and low computational costs, only 2D case is modelled and with symmetrical boundary conditions on the left side.

Prerequisites:
* Basic knowledge of finite element method
* Basic knowledge of FreeCAD FEM workbench or other preprocessing software for CalculiX

First step is to prepare common CalculiX analysis and put CalculiX input file into your working directory (special folder for each optimization model) together with files from GitHub (_beso_main.py, beso_conf.py, beso_lib.py, beso_separate.py, beso_filters.py_). You can use native [CalculiX](http://dhondt.de/) pre/postprocessor GraphiX, or you can create a mesh in [Salome](http://salome-platform.org/) or [GMSH](http://gmsh.info/) and use [CalculiX Launcher](http://calculixforwin.blogspot.cz/2015/05/calculix-launcher.html) or [PrePoMax](http://lace.fs.uni-mb.si/wordpress/borovinsek/?page_id=41) for preprocessing. Perhaps easiest way for the beginning is to use FreeCAD, which contains CalculiX solver, GMSH mesher and has basic pre/postprocessing capabilities which are user friendly.
![schema.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/schema.png)

# Preparing common analysis in FreeCAD
I used FreeCAD 0.17.10993. Geometry was made simply as one rectangular plane object.

Boundary conditions were applied on geometry: left edge is in the symmetry plane, constrained in x and z direction, right bottom corner is simply supported constrained in y and z direction, force 100 N is applied on the top left corner (which is imagine the middle of whole beam).

Material was defined with E = 210000 MPa, μ = 0.3. Shell thickness was set to 1 mm.

Finally 1 mm size 1st order quad mesh was generated with those parameters:  
`Algorithm 2D = DelQuad`  
`Characteristic length max = 1 mm`  
`Element order = 1st`  
`Recombine = True`

FreeCAD file [freecad_input.FCStd](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/freecad_input.FCStd) and generated input file [Plane_mesh.inp](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/Plane_mesh.inp)

# Optimization settings – for achieving goal mass
After you generated CalculiX .inp input file (e.g. in FreeCAD as explained above) you can check if it runs correctly (to prevent searching for mistake in optimization settings instead of in the original input file).

Settings are in the _beso_conf.py_ file which is easier to read if you open it in the text editor supporting python highlighting.

First set path to the CalcliX solver – you can use launcher from FreeCAD installation, e.g.  
`path_calculix = "d:\\soft\FreeCad\\FreeCAD_0.17.10993_x64_dev_win\\bin\\ccx"`

Set name of your input file, e.g. input generated from FreeCAD  
`file_name = "Plane_Mesh.inp"`

Then set parameters for the mesh domain to be recognised by optimization code. It is needed to open .inp file and a find (ctrl+F “*ELSET”) a name of the element set to fill elset_name, e.g.:  
`elset_name = "SolidMaterialElementGeometry2D"`

**Other settings below are for this example same as on GitHub**, so you don't need to modify them.

Optimization make sense if at leas 1 domain is optimized:  
`domain_optimized[elset_name] = True`

Here is a list of effective densities for “void” (removed) material (very low value e.g. 1e6) and “solid” material (1):  
`domain_density[elset_name] = [1e-6, 1]`

Similarly thickness may change during optimization, but in our case it is still 1 mm for “void” and “solid” states:  
`domain_thickness[elset_name] = [1.0, 1.0]`

Shell element thickness will be rewritten as well as their offset, that is why here is input also for offset:  
`domain_offset[elset_name] = 0.0`

Set allowable stress for each state, first value is for “void” state which has high value (e.g.450e6 MPa) to be far from failure, second value is for “solid” state/material which is real allowable stress (450 MPa)  
`domain_FI[elset_name] = [[("stress_von_Mises", 450.0e6)],`  
`                         [("stress_von_Mises", 450.0)]]`

Set material cards for “void” (E = 210000e-6 MPa, μ = 0.3) and “solid” (real material E = 210000 MPa, μ = 0.3) states, which will be used to overwrite material in .inp file:  
`domain_material[elset_name] = ["*ELASTIC \n210000e-6,  0.3",`  
`                               "*ELASTIC \n210000,  0.3"]`

We have only one domain for whole mesh, so we don't need to define parameters again for other domains.

Set goal mass to 40% of initial mass  
`mass_goal_ratio = 0.4`

By default all elements will start with “solid” state (second values in lists)  
`continue_from = ""`

Set “simple” filter with radius 2 mm (which is 2 times mesh size)  
`filter_list = [["simple", 2.0]]`

It is possible to use another filters instead, but it is not this case, so set filter_on_sensitivity = 0:  
`r_min = 2.0
filter_on_sensitivity = 0`

Set those advanced settings:  
`cpu_cores = 0`  
`FI_violated_tolerance = 1`  
`decay_coefficient = -0.2`

Since shell elements are not bended it is enough to use `shells_as_composite = False` and using True is not possible because CalculiX 2.11 supports only S8R element type for composite  
`shells_as_composite = False`

`reference_points = "integration points"`  
`reference_value = "max"`  
`sensitivity_averaging = False`

In each iteration 1% of actual (relative) mass of optimization domains will be added and 3% will be removed  
`mass_addition_ratio = 0.01`  
`mass_removal_ratio = 0.03`  
`ratio_type = "relative"`

`iterations_limit = 0`  
`tolerance = 1e-3`

Only each 10th iteration results will be saved into .inp files to be displayed later  
`save_iteration_results = 10`  
`save_iteration_format = "inp"`

# Running optimization
There are more ways to run optimization:

1. Directly run _beso_main.py_. You need to have installed Python in your system to be able to run it with double click from your file viewer. It can be advantageous to open terminal (command line), and run beso_main.py by command, since in case of error window with all reports (also from CalculiX) will not close and you can find a problem easier.

2. Use Python console, e.g. QtConsole from Jupyther where I run commands:  
`cd d:\tmp\myworkdirectory`  
`import beso_main`  
Console prints optimization messages and python errors, but not CalculiX reports.

3. If you don't want care about installing python you can run _beso_main.py_ from FreeCAD since it has python console included. On Windows I used:  
`import os, sys`  
`os.chwd(“d:\\tmp\\myworkdirectory\\”)`  
`sys.path.append(os.getcwd())`  
`import beso_main`  
Note that FreeCAD will freeze without sequential reporting until whole optimization is done.

# Viewing results

Initial settings, several useful values, warning or error messages are printed into _analysis_name.log_ You can look there during running optimization. When optimization is finished values from log file are plotted and saved as png files to the working directory.

See mass being removed from initial “solid” state. Goal mass was achieved in the iteration 45. Since we set domain_density to 1 for “solid” material, mass is in fact in volume units.

![Mass.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/Mass.png)

Check number of violated elements (elements with stress higher then allowable). In our case there was still 0 for both domains.

![FI_violated.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/FI_violated.png)

FI_mean is mean failure index which inform how efficiently is material used, it increases when elements are removed since they are more loaded. FI_mean ended on value slightly more than 0.11 which means that average element stress is still far from allowable (from this point of view structure has still potential to be lighter or can be loaded more). By optimization code FI_mean is used to automatically recognise converged results if relative change in the last 5 iterations in FI_mean is less than prescribed tolerance (e.g. 0.001) which was in the iteration 71 together with achieving automatic limit number of iterations.

![FI_mean.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/FI_mean.png)

FI_max which is maximal failure index (= actual stress divided by allowable stress) inform about extremes in the model. Our model is loaded at 1 node and simple support is also at 1 node and failure index is still under 1 (no element is failing). Visible peak is caused probably by disconnecting some mesh links (see figure below for iteration 41 and 51).

![FI_max.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/FI_max.png)

Resulting mesh is in the Fusion_Mesh_res_mesh1.inp for “solid” material (which is state 1), “void” elements (elements of state 0) are stored in Fusion_Mesh_res_mesh0.inp. You can drag-and-drop first file to FreeCAD and see the mesh or read it in other postprocessor.

![resulting_mesh.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/resulting_mesh.png)

Since we set optimization to save each 10th iteration we can check also those resulting meshes (file11_res_mesh1.inp, file21_res_mesh1.inp,…).

![mesh_changes.png](https://github.com/fandaL/beso/blob/master/wiki_files/example_1/mesh_changes.png)

For those iterations you can also read other other outputs for the whole model (file010.frd and file010.dat, …) which were requested by initial inp file.

# Result notes
1. Although efficiency of remaining material increases, overall stiffness of the part decreases due to material removing.
2. The resulting mesh has not smooth boundary, so you would probably use it for inspiration how to create real part.
3. Stresses used in the algorithm are set to be maximal von Mises stresses from integration points of each element. They are different from stresses in nodes.
4. Quality of the result depends on the input parameters and the mesh.
5. Keep in mind that this code is under development, not comprehensively tested, and the method does not have to give a real mathematical optimum.