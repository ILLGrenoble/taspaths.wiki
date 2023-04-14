[Back to Contents](Home).

This section describes a typical workflow together with demo videos.


## Pathfinding Workflow
Steps to try out the pathfinding functionality:
- Add new walls or obstacles to the scene by selecting "Geometry" -> "Add Wall" / "Add Pillar" from the menu.
- All obstacles can be moved by dragging them via mouse.
- Open the configuration space dialog using the "Calculation" -> "Angular Configuration Space..." menu item.
- Click the "Update Path Mesh" button in the configuration space dialog to compute the roadmap corresponding to the current instrument and wall configuration.
- Click the "Move Current Position" and "Move Target Position" radio buttons and click in the configuration space plot to set and move the start and target positions, respectively. 
- A path from the start to the target position is calculated. It can be directly traced by clicking the "Go" button in the main window's "Path Properties" dock window.


## Demonstration Videos
Basic tutorial videos are available here:
- [Basic pathfinding workflow](https://youtu.be/xs2BLuppQPQ).
- [Visualising the instrument's angular configuration space](https://youtu.be/WPUCVzMDKDc).

First instrumental test at the [MIRA spectrometer](https://doi.org/10.1016/j.nima.2017.09.063):
- [Moving the instrument around an obstacle](https://youtu.be/F0SAQp00he4).


## Scripting
Examples for scripting *TAS-Paths* using *Python* can be found [here](https://github.com/ILLGrenoble/taspaths/tree/master/script_tests).  
To start one of the scripts, [download](https://raw.githubusercontent.com/ILLGrenoble/taspaths/master/script_tests/workflow.py) and run it using `python3 workflow.py`.  
Note that *TAS-Paths'* *Python* package must be installed for scripting to work (which, by default, is the case for the *Ubuntu* builds, but not for the *Mac* version).
