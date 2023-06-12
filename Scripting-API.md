[Back to Contents](Home).

*TAS-Paths* can be scripted using *Python*, for which an overview of the API is given below.  
Fully working example scripts can be found [here](https://github.com/ILLGrenoble/taspaths/tree/master/script_tests).  

Instructions on building the more detailed lower-level C++ API documentation are given [here](Compiling-TAS-Paths).


## Scripting API
The following relevant classes can be found in the module *taspaths*, they each have a corresponding
lower-level C++ class in the [*TAS-Paths* core library](https://github.com/ILLGrenoble/taspaths/tree/master/src/core).


### Class *TasCalculator*
The class *TasCalculator* calculates instrument angles from positions in reciprocal crystal space, it corresponds to [this C++ header](https://github.com/ILLGrenoble/taspaths/blob/master/src/core/TasCalculator.h).
It possesses the following relevant methods:
  - *SetScatteringSenses(monochromator, sample, analyser)*:  
    Sets the angular senses of the monochromator, sample, or analyser to either counter-clockwise (True),
    or clockwise (False).
  - *SetSampleLatticeConstants(a, b, c)*:  
    Sets the sample's lattice spacings (in angstroms).
  - *SetSampleLatticeAngles(alpha, beta, gamma)*:  
    Sets the sample's lattice angles (in degrees).
  - *SetSampleScatteringPlane(ux, uy, yz,  vx, vy, vz)*:  
    Sets two (non-collinear) vectors inside the scattering plane of the instrument.
  - *UpdateB()*:  
    Updates the transformation matrix from crystal rlu coordinates to lab coordinates in inverse angstroms.
  - *UpdateUB()*:  
    Updates the transformation matrix from crystal rlu coordinates to lab coordinates in inverse angstroms
    (including the crystal rotation given by the scattering plane).
  - *SetKf(kf)*:  
    Sets the instrument to fixed-kf mode with the given value of kf in inverse angstroms.
  - *SetKi(ki)*:  
    Sets the instrument to fixed-ki mode with the given value of ki in inverse angstroms.
  - *GetAngles(h, k, l, E)*:  
    Calculates the instrument angles corresponding to a momentum transfer of Q = (h, k, l)
    and an energy transfer of E.


### Class *InstrumentSpace*
The class *InstrumentSpace* represents a triple-axis instrument and the obstacles in its space, it corresponds to [this C++ header](https://github.com/ILLGrenoble/taspaths/blob/master/src/core/InstrumentSpace.h).
Relevant methods of this class are:
  - *load(file_name, instrument_space)*:  
    This static method loads an instrument definition given by a file name into an instrument space object.


### Class *PathsBuilder*
The *PathsBuilder* class is responsible for calculating paths meshes (road maps) and paths, it corresponds to [this C++ header](https://github.com/ILLGrenoble/taspaths/blob/master/src/core/PathsBuilder.h).
Relevant methods of this class are:
  - *AddConsoleProgressHandler()*:  
    Shows progress messages on the console.
  - *SetInstrumentSpace(instrument_space)*:  
    Sets the instrument space (see *InstrumentSpace* class above) to work on.
  - *SetTasCalculator(tas_calc)*:  
    Sets the triple-axis calculator (see *TasCalculator* class above) to work with.
  - *StartPathMeshWorkflow()*:  
    Starts a path mesh calculation.
  - *FinishPathMeshWorkflow(success)*:  
    Ends a path mesh calculation.
  - *CalculateConfigSpace(a2_delta, a4_delta,  a2_begin, a2_end,  a4_begin, a4_end)*:  
    Calculates the obstacle regions in the angular configuration space.
    The monochromator a2 variables can alternatively refer to the analyser a6 in case kf is not fixed.
  - *CalculateWallContours(simplify, convex_split)*:  
    Calculates the contour lines of the obstacle regions.
  - *CalculateLineSegments(use_region_function)*:  
    Calculates the lines segments and groups.
  - *CalculateVoronoi(group_lines, voronoi_backend, use_region_function)*:  
    Calculates the voronoi diagram.
    The backend can either be taspaths.VoronoiBackend_BOOST or taspaths.VoronoiBackend_CGAL.
  - *CalculateWallsIndexTree()*:  
    Saves all wall position in an index tree for more efficient position lookup.
  - *FindPath(a2_start, a4_start, a2_end, a4_end, path_strategy)*:  
    Calculates a path from (a2_start, a4_start) to (a2_end, a4_end) using a given strategy.
    The strategy can either be taspaths.PathStrategy_SHORTEST or taspaths.PathStrategy_PENALISE_WALLS.
    The monochromator a2 variables can alternatively refer to the analyser a6 in case kf is not fixed.
  - *GetPathVerticesAsPairs(path, subdivide_lines, use_degrees)*:  
    Gets individual vertices on an instrument path.
  - *SaveToLinesTool(xml_file)*:  
    Saves the path to the line segment helper tool.
