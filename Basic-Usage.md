[Back to Contents](Home).


## Setting up Crystal Coordinates
To set up the transformation from crystal to lab coordinates, enter the crystal's lattice constants and angles in the "Sample Crystal" -> "Lattice" tool panel. The scattering plane accessible to the instrument is set up by entering any two vectors spanning it in the corresponding panel.

Having set up the crystal allows to enter positions in reciprocal space. This is done using the "Crystal Coordinates" tool panel. The position can either be set as the current position of the instrument or as the intended target position for path finding.

The theoretical background is, for example, described [in this paper](https://doi.org/10.1107/S0021889805004875).

Note that if no sample crystal is used and all instrument motion planning is to be done directly via the axis angles, setting up crystal coordinates is not needed.


## Setting up Start and Target Positions
The start and the target instrument configurations can either be set up using crystal coordinates (see above), or by directly entering the desired instrument angles. Instrument angles can be specified either graphically by dragging and dropping an axis of the triple-axis spectrometer in the instrument viewer or by editing the angles in the "Instrument Properties" tool panel.

The start position is always identical to the current instrument position. The target position can be set by clicking "Set Current Angles as Target" (when directly using the angles) or by clicking "Set as Target Angles" when using crystal coordinates.


## Adding and Editing Obstacles

Obstacles are placed in instrument space by selecting "Geometry" -> "Add Pillar"/"Add Wall" from the main menu. An object with default properties will be placed. It can be moved by drag-and-drop. Properties like the radius in case of a pillar can be changed by right-clicking the object in the instrument viewer and selecting "Object Properties...".

All objects in instrument space can be directly accessed using "Geometry" -> "Object Browser..." from the menu.


## Calculating Paths
