## Prerequisites

The following table shows the dependencies for Calcam to work.

| Dependancy | import name | Tested versions  | Notes |
| :---------  |:------------------| :----------------|:---------|
| Python     |                    |  2.7 - 3.5       | * 64-bit highly recommended to avoid running out of memory.<br>* Saved results created in Python 3 may not be readable by <br>Calcam under Python 2. |
| NumPy      | numpy              |                  |           |
| SciPy      | scipy              |                  |           |
| MatPlotLib | matplotlib         |                  |           |
| VTK        | vtk                | 5.10 - 7.1       | * VTK must be built with Qt support and python wrapping.         |
| OpenCV     | cv2                | 2.4 - 3.0        | * Fisheye model calibration only available when using 3.0+ |
| PyQt       | PyQt4 or PyQt5     | 4.X - 5.X        |           |

The easiest way to get a Python environment which has the necessary modules is to use a distribution such as [Enthought Canopy](https://www.enthought.com/product/canopy/) (recommended) or [Python (x,y)](https://python-xy.github.io/). If not using one of these, the dependency which usually causes most trouble to get up & running is usually VTK.