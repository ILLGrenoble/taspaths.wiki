[Back to Contents](Home).


*TAS-Paths* is a system to find safe paths for moving triple-axis spectrometers from one set of crystal coordinates (or direct axis angles) to another.
It can be controlled by either a GUI or by scripting, here we describe the GUI.


## Main Window
The main window is divided into several parts, which are each described in the following sub-sections.


### Instrument Viewer
The central part of the user interface is occupied by the three-dimensional instrument viewer. The instrument viewer shows the current position of the instrument as well as of obstacles placed in the instrument space. 
The view can be zoomed by using the mouse wheel and rotated by holding the right mouse button.

All components in the view can be moved by dragging and dropping via the mouse. Right-clicking on any element in the 3-d view allows to change its properties.


### Tool Panels
Information about the current configuration is visible in the tool panels, which are located to both sides of the instrument viewer. Launching the calculations is also done from here.

#### Instrument Properties
The *instrument properties* panel shows the current angles of the three axes of the instrument including the sample angles. Each axis contains a pair of angles, namely the *crystal angles* and the *scattering angles*. The former are the internal rotations of the monochromator, sample, and analyser crystals, the latter ones are the rotations of the corresponding outgoing axes. For the monochromator and analyser the scattering angle is just twice the respective crystal angle.
The *scattering senses* check boxes determine if the corresponding axis angles are rotated in the counterclockwise or the clockwise sense.

#### Sample Crystal
In order to calculate crystal coordinates, the geometry of the sample crystal's unit cell can be set up here using the *lattice* input fields. The *scattering plane* determines the orientation of the crystal.

#### Crystal Coordinates
Using the information from the *sample crystal* panel, crystal coordinates are translated to instrumental angles in this tool panel. The angles can then be set as the current instrument position using the button *Set as Current Angles* or be defined as the target position for the path calculation using the button *Set as Target Angles*.

#### Path Properties
The actual motion planning is done in this panel. The start angles for the instrument path calculation are already given by the current instrument position, while the *target scattering angles* can be set up here. Whether the path tracker will move the monochromator or the analyser depends on which energy selection mode has been defined (this is done using the *kf = const.* checkbox in the *crystal coordinates* panel.

The roadmap, which is the mesh of possible paths, is calculated by clicking the *Update Path Mesh*. The path mesh needs to be updated whenever an obstacle is moved or a basic instrument mode is changed.

Once a set of target angles has been chosen, the instrument path can be visualised by clicking the *play* button next to the *update path mesh* button.

#### Camera Properties
The camera for the instrument viewer can be configured here. For example, perspective or parallel projection can be selected.



## Angular Configuration Space Window
From the main window, the angular configuration space dialog can be opened by selecting "Calculation" -> "Angular Configuration Space..." in the menu. Here, allowed (blue shading shading) and disallowed (red shading) instrumental angles are displayed together with the roadmap (lines) and the current path (yellow line).

Paths can also directly recalculated from this dialog, by simply placing new start and target positions. This is done by clicking *Move Current Position* or *Move Target Position* at the bottom of the window and clicking anywhere in the plot.



## Object Browser Window
The object browser shows a hierarchical representation of the geometrical objects in instrument space (e.g. obstacles) and allows to edit their properties. It is accessed using "Geometry" -> "Object Browser..." from the main menu.
