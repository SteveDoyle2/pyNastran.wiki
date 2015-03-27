###### Walkthrough of how to install the project

## There is some serious dust on this page, so beware...Google Code's section will be more accurate if you're installing v0.6.

# Introduction
 * pyNastran is an easy package to install once you have the required Python modules.  It's a pure Python package so you shouldn't have too many problems.
 * The OP4 reader is a bit harder to get working, but is an optional package that requires building of C code in addition to requiring Cython.  Assuming you can build one of the sample Cython examples, it'll work.  As it requires extra work (and breaks the auto-documentation), it is no longer distributed, but may be installed for "developers".  See Google Code for info on how to install it.
 * It is recommended that all users install pyNastran as developers for now as v0.7 is nearing completion and v0.6 is very old.

# User Overview
 * Install Python 
    * v0.6 - Python 2.6-2.7, 3.1-3.2
    * v0.7 - Python 2.7, 3.2-3.4
 * Install numpy, scipy, vtk, pyQt4 (Python 2.x)
 * Install numpy, scipy, distribute (Python 3.x)
 * [Download](https://github.com/SteveDoyle2/pynastran/wiki/Downloads) the latest pyNastran release
 * Extract the zip file
 * Navigate to pyNastran directory on the command line
 * run `python setup_user.py develop` to install the package

# Install Procedure - User

## Download Python
v0.6 was mainly tested against Python 2.7 and Python 3.2.  v0.7 was mainly tested against Python 2.7 and Python 3.4.

I recommend [Anaconda Python](https://store.continuum.io/cshop/anaconda/), but [WinPython](http://winpython.sourceforge.net/) and base [Python](https://www.python.org/downloads/) with the unofficial [Windows binaries](http://www.lfd.uci.edu/~gohlke/pythonlibs/) are also good choices.  Make sure to get 64-bit Python, so memory usage becomes a non-issue.  It shouldn't matter too much as long as your packages versions (e.g. numpy/scipy) are consistent.  Python 2.6, 2.7, 3.2, 3.3, and 3.4 should be fine.

That said, pyNastran's package requirements are at least 1 year old at the time of release.  If you require an older version, try changing version requirements in `setup_yser.py`.  It shouldn't be that different, but pyNastran does make use of numpy's "new" axis option in `numpy.linalg.norm`, so .

#### Additional packages:
 * [scipy](http://scipy.org/)
 * [numpy 1.9+](http://numpy.org/)
 * [vtk 5.x or 6.x](http://www.vtk.org/VTK/resources/software.html) (for the GUI)
 * [wxPython](http://wxpython.org/download.php#stable) (for the GUI in v0.6; BDF/OP2/OP4 popups in v0.7)
 * [distribute_setup.py](http://pypi.python.org/pypi/distribute) (for Python 3.x)
 * [PyQt4](http://www.riverbankcomputing.com/software/pyqt/download)  (for the GUI in v0.7; BDF/OP2/OP4 popups in v0.7)

## Download Distribute_Setup.py (Python 3.x ONLY)
 * Download [distribute_setup.py](http://pypi.python.org/pypi/distribute) to replace setuptools.  pyNastran needs it to run setup.py.

## Download pyNastran
 * Click the downloads page and download the most recent [\*.zip version](https://github.com/SteveDoyle2/pynastran/archive/master.zip) or [clone](github-windows://openRepo/https://github.com/SteveDoyle2/pynastran) it using Git.

## Install pyNastran
 * Navigate to pyNastran directory on the command line.  The `setup.py` file should exist in the current directory.
 * run `python setup_user.py develop` to install pyNastran.  Don't type `python setup.py install` (for v0.6).

Enjoy!

# Developer Overview
 * Install Python
 * Install numpy, scipy, vtk, PyQt4 / wxPython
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
>>> git.exe clone --branch v0.7 --progress -v "https://github.com/SteveDoyle2/pyNastran.git" "C:\work\pyNastran_v0.7"
```

If this seems hard, try TortoiseGit.  It's much easier.

## Create the Documentation
 * Navigate to `pyNastran/docs_sphinx` directory on the command line
 * Follow the instructions in `README.txt`
 * run sphinx to generate the documentation or just use the [web docs](http://pynastran-git.readthedocs.org/en/latest/)