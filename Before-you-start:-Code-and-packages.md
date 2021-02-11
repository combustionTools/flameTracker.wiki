Note: Windows users have the option to donwload the latest release with the executable file of the Flame Tracker [[Before you start: Release installation]]; in you already installed the Flame Tracker, you can skip this section and jump to [[Getting started: Opening images and videos]].

Based on your operating system, use the appropriate folder (flameTracker_Win or flameTracker_Mac) available in combustionTools/flameTracker/scripts. Each folder contains five python files, and flameTracker.py is the main one containing the GUI structure.

The packages required to run the code are (they can be installed with pip):

- Pyqt5 (https://pypi.org/project/PyQt5/)
- openCV (https://opencv.org)
- NumPy (https://numpy.org)
- PyQtgraph (http://www.pyqtgraph.org)

One of the source codes in the PyQtgraph package ('legendItems.py') related to the legend visualization has been modified. The version used by the Flame Tracker is in combustionTools/flameTracker/scripts/other. You should replace the original LegendItem.py file in the package folder .../site-packages/pyqtgraph/graphicsItems/legendItems.py; the path of the site-packages folder depends on where you installed python. If you don't know the location, you can type 'python -m site' in the Command Prompt (Windows) or in the Terminal (MacOS) to see the folder path. Note that the path you're trying to access might be hidden, in that case make sure you check the 'Hidden items' box in the File Explorer (Windows) or click on 'Go > Go to Folder...' and type the path in the Finder (MacOS).

At this point, you should be able to run flameTracker.py using the Command Prompt (Windows), or the Terminal (MacOS).