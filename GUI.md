######Features of the Graphical User Interface

# Setup Note
Download the entire package from Github or just the [GUI](https://sourceforge.net/projects/pynastran/files/?source=navbar) executable.  This version corresponds to v0.8-dev and is documented below.

If you download the source (either v0.7.2 or v0.8-dev/master), make sure you follow the [Installation Guide](https://github.com/SteveDoyle2/pyNastran/wiki/Installation) and use **setup.py develop** and not **setup.py install**.  

If you're using Python 3.x with v0.7.2, the GUI will **not** work because [VTK](http://www.vtk.org/Wiki/VTK/Python_Wrapping_FAQ) does not support Python 3.  v0.8-dev supports Python 3.x.

[Click here for more information regarding the v0.8-dev GUI](http://pynastran-git.readthedocs.io/en/latest/quick_start/gui.html).

# Introduction (v0.7)

The Graphical User Interface (GUI) looks like:

![GUI](https://github.com/SteveDoyle2/pynastran/blob/master/pyNastran/gui/qt.png)

The v0.7 GUI also has a sidebar and transient support.

# Running the GUI
On the command line:


```
>>> pyNastranGUI

To view the options:
>>> pyNastranGUI --help

Usage:
  pyNastranGUI [-f FORMAT] [-i INPUT] [-o OUTPUT]
                  [-s SHOT] [-m MAGNIFY] [-p SCRIPT]
                  [-q] [-e] [-n | -c]
  pyNastranGUI -h | --help
  pyNastranGUI -v | --version

Options:
  -h, --help                  show this help message and exit
  -f FORMAT, --format FORMAT  format type (cart3d, lawgs, nastran, panair,
                                           stl, tetgen, usm3d)
  -i INPUT, --input INPUT     path to input file
  -o OUTPUT, --output OUTPUT  path to output file
  -p SCRIPT, --pyscript SCIPRT  path to script file
  -s SHOT, --shots SHOT       path to screenshot (only 1 for now)
  -m MAGNIFY, --magnify       MAGNIFY how much should the resolution on a picture be magnified (default=1)
  -q, --quiet                 prints debug messages (default=True)
  -e, --edges                 shows element edges as black lines (default=False)
  -n, --nodalResults          plots nodal results (default)
  -c, --centroidalResults     plots centroidal results
  -v, --version               show program's version number and exit
```

The **solidBending.bdf** and **solidBending.op2** files have been included as examples that work in the GUI.  They are inside the "models" folder (at the same level as setup.py).

# Features
 * limited results support
 * Command line interface
 * Scripting capability
 * Take a Screenshot (menu/button/keyboard)
 * Snap to Axis (keyboard)
 * Change Background Color (menu)

# Supported Elements
 * CQUAD4 / CQUAD8
 * CTRIA3 / CTRIA6
 * CTETRA4 / CTETRA10
 * CHEXA8 / CHEXA20
 * CPENTA6 / CPENTA15
 * CSHEAR
 * CQUADR / CTRIAR
 * CBAR / CBEAM / CROD / CONROD / CELASx (displayed as lines)
 * CAERO1 (shown in yellow)
 * CONM2 (shown in yellow as points)
 
# BDF Requirements 
 * Entire model can be cross-referenced
 * Same requirements as BDF (include an executive/case control deck, define all cross-referenced cards, etc.)

# Scripting 
GUI commands are logged to the window with their call signature.  Users may then use a custom Python script to take many pictures, show the sub-caero panels, etc.  A sample CAERO script that shows individual CAERO subpanels (instead of just the outline of the CAERO panel) is provided with the download.

For example, a model with CAERO elements:

![GUI](https://github.com/SteveDoyle2/pynastran/blob/v0.7/pyNastran/gui/caero.png)

can use the script:
```
self.show_cid = [1, 110000]
self.is_sub_panels = True
```
and is called using:
```
pyNastranGUI -f nastran -i bwb.bdf --script script.py
```
which creates (after a few clicks of "Reload model" to set the variables properly or more scripting):

![GUI](https://github.com/SteveDoyle2/pynastran/blob/v0.7/pyNastran/gui/caero_subpanels.png)

Scripting may be used to call any function in the GUI class.  This includes dynamically loading geometry/results, changing results, taking screenshots, rotating the model, etc.  Most of these commands are written to the `COMMAND` output.

### Versioning Note
The GUI download is typically newer than the latest release version.

## Additional Formats

The following results are supported:
   * **Nastran** ASCII input (\*.bdf, \*.nas, \*.dat, \*.pch); binary output (\*.op2)
     * real results only (no complex data)
     * stress, strain (centroidal)
     * displacement, eigenvector, temperature, SPC forces, MPC forces, load vector, (nodal)
   * **Cart3d** ASCII/binary input (\*.tri); ASCII output (\*.triq)
     * Node ID (nodal)
     * Element ID (centroidal)
     * Region (centroidal)
     * Cp, p, U, V, W, E, rho, rhoU, rhoV, rhoW, rhoE, Mach (centroidal/nodal)
     * Normal X/Y/Z (nodal/centroidal)
   * **LaWGS** input (\*.wgs)
   * **Panair** input (\*.inp); output (agps, \*.out)
     * Patch ID
     * Normal X/Y/Z
     * Centroid X/Y/Z (centroidal)
     * Area (centroidal)
     * Node X/Y/Z (nodal)
     * Cp (nodal/centroidal)
   * **STL** ASCII/binary input (\*.stl)
     * Normal X/Y/Z
   * **Tetgen** input (\*.smesh)
   * **Usm3d** surface input (\*.front, \*.cogsg); volume input (\*.cogsg); volume output (\*.flo)
     * Boundary Condition Region (centroidal)
     * Node ID (nodal)
     * Cp, Mach, T, U, V, W, p, rhoU (nodal)

### Graphical Issues
You'll have the best performance if you run the GUI on Windows with an new NVIDIA graphics card and on a desktop.

If you're having issues, you should update the driver for your graphics card, especially if you have a laptop or Radeon card. For a desktop machine, go to the web site of the manufacturer of the graphics card. For a laptop, you should normally go to the web site of the laptop manufacturer, though for NVIDIA you may now find a newer driver available from NVIDIA.

Issues include:
  1. the backfaces of elements not being colored
  2. the GUI not working

# v0.8-dev Gui

This section is a work in progress.

## Features (v0.8)

Many new features have been added in v0.8.
 - nodal/element-based results at the same time
 - results may be shown alongside geometry
 - attach multiple OP2 files
 - displacement/eigenvectors now shown as a deformation (real)
 - SPC/MPC/RBE constraints are viewable
   - can edit properties (e.g. color/opacity/size) using `Edit Geometry Properties...` on the `View` menu
   - additional points may be added with the `-u` option
   - bar/beam element orientation vectors
 - attach custom CSV (comma-delimited) or .txt (space/tab-delimited) files as either node-based or element-based results
 - legend is more robust
 - clipping customization menu
 - save view menu
 - supports SPOINTs
 - improved scripting
 - edges flippable from menu now


# Running the GUI
On the command line:


```
>>> pyNastranGUI

To view the options:
>>> pyNastranGUI --help

  pyNastranGUI [-f FORMAT] [-i INPUT] [-o OUTPUT...]
                  [-s SHOT] [-m MAGNIFY]
                  [-g GSCRIPT] [-p PSCRIPT]
                  [-u POINTS_FNAME...]
                  [-q]
  pyNastranGUI -h | --help
  pyNastranGUI -v | --version

Options:
  -h, --help                        show this help message and exit
  -f FORMAT, --format FORMAT  format type (cart3d, lawgs, nastran, panair,
                                           plot3d, stl, tetgen, usm3d)
  -i INPUT, --input INPUT           path to input file
  -o OUTPUT, --output OUTPUT        path to output file
  -g GSCRIPT, --geomscript GSCRIPT  path to geometry script file (runs before load geometry)
  -p PSCRIPT, --postscript PSCRIPT  path to post script file (runs after load geometry)
  -s SHOT, --shots SHOT             path to screenshot (only 1 for now)
  -m MAGNIFY, --magnify             how much should the resolution on a picture be magnified (default=1)
  -u POINTS_FNAME, --user_points POINTS_FNAME  add user specified points to an alternate grid (repeatable)
  -q, --quiet                       prints debug messages (default=True)
  -v, --version                     show program's version number and exit
```

The standard way to run the code:
```
pyNastranGUI -f nastran -i model.bdf -o model1.op2 -o model2.op2
```