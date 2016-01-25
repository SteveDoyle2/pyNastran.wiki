###### Walkthrough of how to install the project

# Introduction
 * pyNastran is an easy package to install once you have the required Python modules.  It's a pure Python package so you shouldn't have too many problems.
 * The OP4 reader is a bit harder to get working, but is an optional package that requires building of C code in addition to requiring Cython.  Assuming you can build one of the sample Cython examples, it'll work.  As it requires extra work (and breaks the auto-documentation), it is no longer distributed, but may be installed for "developers".
 * It is recommended that all users install pyNastran as developers for now as v0.7 is nearing completion and v0.6 is very old.

# User Overview (v0.7)
 * Install Python 
    * v0.7 - Python 2.7, 3.2-3.4
      * Install numpy, scipy, vtk, pyQt4 (Python 2.x)
      * Install numpy, scipy, distribute (Python 3.x)

 * [Download](https://github.com/SteveDoyle2/pynastran/wiki/Downloads) the latest pyNastran release
 * Extract the zip file
 * Navigate to pyNastran directory on the command line
 * run `python setup_user.py develop` to install the package

# User Overview (v0.8-dev)
 * Install Python 
    * v0.8 - Pyhton 2.7.7, 3.3-3.5
      * Install numpy, scipy, pandas, vtk, pyQt4 (Python 2.x)
      * Install numpy, scipy, pandas (Python 3.x)

 * Clone the latest pyNastran release from Github ([How to use Github](https://help.github.com/articles/cloning-a-repository/))
 * Navigate to pyNastran directory on the command line
 * run `python setup.py develop` to install the package

# Install Procedure - User

## Download Python
v0.7 was mainly tested against Python 2.7 and Python 3.4.  v0.8 was mainly tested against Python 2.7.8 and Python 3.5.

I recommend [Anaconda Python](https://store.continuum.io/cshop/anaconda/), but [WinPython](http://winpython.sourceforge.net/) and base [Python](https://www.python.org/downloads/) with the unofficial [Windows binaries](http://www.lfd.uci.edu/~gohlke/pythonlibs/) are also good choices.  Make sure to get 64-bit Python, so memory usage becomes a non-issue.  It shouldn't matter too much as long as your packages versions (e.g. numpy/scipy) are consistent.  Python 2.7.8, 3.3, and 3.4 should be fine.

That said, pyNastran's package requirements are tested with packages no older than 1 year at the time of release.  If you require an older version, try changing version requirements in `setup_user.py`.  It shouldn't be that different, but pyNastran does make use of numpy's "new" axis option in `numpy.linalg.norm` and there was a major bug fix in Python 2.7.8, so buyer beware.

#### Additional packages:
 * [scipy](http://scipy.org/)
 * [numpy 1.9+](http://numpy.org/)
 * [vtk 5.x or 6.x](http://www.vtk.org/VTK/resources/software.html) (for the GUI)
 * [wxPython](http://wxpython.org/download.php#stable) (for the GUI in v0.6; BDF/OP2/OP4 popups in v0.7)
 * [distribute_setup.py](http://pypi.python.org/pypi/distribute) (for Python 3.x)
 * [PyQt4](http://www.riverbankcomputing.com/software/pyqt/download)  (for the GUI in v0.7; BDF/OP2/OP4 popups in v0.7)
 * [pandas](http://pandas.pydata.org/) (optional way to use the OP2 in iPython; v0.8)

## Download Distribute_Setup.py (Python 3.x ONLY)
 * Download [distribute_setup.py](http://pypi.python.org/pypi/distribute) to replace setuptools.  pyNastran v0.7 needs it to run setup.py.

## Download pyNastran
 * Click the downloads page and download the most recent [\*.zip version](https://github.com/SteveDoyle2/pynastran/archive/master.zip) or [clone](github-windows://openRepo/https://github.com/SteveDoyle2/pynastran) it using Git.

## Install pyNastran
 * Navigate to pyNastran directory on the command line.  The `setup.py` file should exist in the current directory.
 * run `python setup_user.py develop` or `python setup_user.py install` to install pyNastran.

Enjoy!

# Developer Overview
 * Install Python
 * Install numpy, scipy, vtk, pandas, PyQt4 / wxPython
 * Install Sphinx, GraphViz, alabaster (for documentation)
 * Install Git
 * Use Git to clone pyNastran and checkout the `master`
 * Navigate to pyNastran directory on the command line.  The `setup.py` file should exist in the current directory.
 * run `python setup.py develop` or `python setup.py install` to install the package

 * **Note:** The GUI requires PyQt4, but the BDF, OP2, F06, and OP4 have support for either wxPython or PyQt4 to select a file explicitly.

# Install Procedure - Developer

## Install Git
 * download & install [Git](http://git-scm.com/downloads/guis).  There are multiple clients (I use `Github for Windows` combined with [TortoiseGit](https://code.google.com/p/tortoisegit/)).
 * checkout/clone the code by typing
```
>>> git clone https://github.com/SteveDoyle2/pynastran
```
or using a GUI and cloning the project.

To checkout a branch:
```
>>> git.exe clone --branch v0.8 --progress -v "https://github.com/SteveDoyle2/pyNastran.git" "C:\work\pyNastran_v0.8"
```

If this seems hard, try TortoiseGit.  It's much easier.

## Create the Documentation
 * Navigate to `pyNastran/docs_sphinx` directory on the command line
 * Follow the instructions in `README.txt`
 * run sphinx to generate the documentation or just use the [web docs](http://pynastran-git.readthedocs.org/en/latest/)