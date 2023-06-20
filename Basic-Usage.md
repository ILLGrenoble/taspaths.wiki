[Back to Contents](Home).

Typical tasks for using *TAS-Paths* are described here.


## Setting up Crystal Coordinates
To set up the transformation from crystal to lab coordinates, enter the crystal's lattice constants and angles in the "Sample Crystal" -> "Lattice" tool panel. The scattering plane accessible to the instrument is set up by entering any two vectors spanning it in the corresponding panel.

Having set up the crystal allows to enter positions in reciprocal space. This is done using the "Crystal Coordinates" tool panel. The position can either be set as the current position of the instrument or as the intended target position for path finding.

The theoretical background is, for example, described [in this paper](https://doi.org/10.1107/S0021889805004875).

Note that if no sample crystal is used and all instrument motion planning is to be done directly via the axis angles, setting up crystal coordinates is not needed.


## Setting up Start and Target Positions
The start and the target instrument positions can either be set up using crystal coordinates (see above), or by directly entering the desired instrument angles. Instrument angles can be specified either graphically by dragging and dropping an axis of the triple-axis spectrometer in the 3-d [instrument viewer](Software-Overview) or by editing the angles in the "Instrument Properties" tool panel.

The start position is always identical to the current instrument position. The target position can be set by clicking "Set Current Angles as Target" (when directly using the angles) or by clicking "Set as Target Angles" when using crystal coordinates.


## Adding and Editing Obstacles
Obstacles are placed in instrument space by selecting "Geometry" -> "Add Pillar"/"Add Wall" from the main menu. An object with default properties will be placed. It can be moved by mouse drag-and-drop in the 3-d view. Properties like the radius in case of a pillar can be changed by right-clicking the object in the instrument view and selecting "Object Properties...".

All objects in instrument space can be directly accessed using "Geometry" -> "Object Browser..." from the menu.


## Adding and Editing Instruments
At the moment instrument definitions (e.g. axis lengths) can only be changed by editing the corresponding XML configuration file. The possibility to edit or add instruments more conveniently via the GUI is foreseen for a future version.


## Setting User Limits
User limits for the instrument angles can be set by right-clicking on, for example, the monochromator drum, selecting "Object Properties..." and modifying the settings "outgoing angle lower/upper limit". These will be taken into account when calculating allowed instrument positions.


## Calculating Paths
Every time the geometry changes, for example if an obstacle is added or moved, the path mesh (road map) needs to be recalculated. This is done by clicking the blue "Update Path Mesh" button in the "Path Tracking" tool panel.

Once a valid road map is available, the calculation of the optimal path from the start to the target positions is automatically done. It can be visualised in the 3-d instrument view by clicking the play button in the "Path Tracker" panel.

A plot of the angular configuration space comprising the allowed and forbidden positions as well as the road map and the calculated path can be accessed by selecting "Calculation" -> "Angular Configuration Space..." from the menu.

The vertices of the calculated path can be exported to various formats via "File" -> "Export Path".