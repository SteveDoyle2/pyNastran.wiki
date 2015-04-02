###### Welcome to the pyNastran wiki!

Note the wiki refers to the most current released version (v0.6.1) unless noted.

# Overview
The pyNastran software interfaces to Nastran's complicated input and output files and provides a simplified interface to read/edit/write the various files.  The software is compatible currently being used on Windows, Linux, and Mac.

The **BDF reader/editor/writer** supports about 210 cards including coordinate systems.  Card objects have methods to access data such as Mass, Area, etc.  The BDF writer writes a small field formatted file, but makes full use of the 8-character Nastran field.  The OpenMDAO BDF parametrization syntax is also supported.

The **OP2 reader** supports static/transient/frequency results, which unless analyzing random responses this won't be a problem.  It also supports **F06 Writing** for most of the objects.  Results include: displacement, velocity, acceleration, temperature, eigenvectors, eigenvalues, SPC forces, MPC forces, grid point forces, load vectors, applied loads, strain energy, as well as stress and strain.

The **F06 reader** works for simple problems, but it's still preliminary.  At this point, you should just use the OP2 reader.  It's faster, more robust, and supports more results.  The F06 reader is more used as a verification tool for the OP2 reader.

The **Cython OP4 reader** supports ASCII and binary dense matrices.  The **Python OP4 reader** supports ASCII and binary sparse and dense matrices.

A simple [GUI](https://github.com/SteveDoyle2/pynastran/wiki/GUI) has been developed that can view BDF models and display static stress results from the OP2.


# Project Features
 * [BDF](https://github.com/SteveDoyle2/pynastran/wiki/BDF) reading/editing/writing
 * [F06](https://github.com/SteveDoyle2/pynastran/wiki/F06) reading/writing
 * [OP2](https://github.com/SteveDoyle2/pynastran/wiki/OP2) reading, F06 writing
 * [OP4](https://github.com/SteveDoyle2/pynastran/wiki/OP4) dense matrix reading
 * [GUI](https://github.com/SteveDoyle2/pynastran/wiki/GUI) for displaying a BDF and OP2 stresses
 * About 210 supported BDF cards; some with methods (e.g. mass, area, volume, centroid, thickness, length, nsm)
 * [install](https://github.com/SteveDoyle2/pynastran/wiki/Installation) script
 * automated [documentation](https://github.com/SteveDoyle2/pynastran/wiki/DeveloperDocs) using Doxygen
 * list of <A href="https://github.com/SteveDoyle2/pynastran/blob/v0.6/dev/bdf_readWrite.txt">BDF cards</A>
 * list of <A href="https://github.com/SteveDoyle2/pynastran/blob/v0.6/dev/op2_reading.txt">OP2 Tables</A>
 * list of <A href="https://github.com/SteveDoyle2/pynastran/blob/v0.6/dev/f06_readWrite.txt">F06 Tables</A>
 * more technical version of features see the <A href="https://github.com/SteveDoyle2/pynastran/blob/v0.6/releaseNotes.txt"> Release Notes</A>

## GUI Features
 * Tested on Windows & Linux
 * Buttons for loading a BDF and an OP2
 * Limited results viewing (only stress)
 * Show Element Edges (using command line argument)

## BDF Features
 * "Card Objects" store relevant card data (entries are typically the same as the QRG) and when printed, automatically print in Nastran small field format (8-character fields)
 * reading/editing methods for case control decks
 * add/delete methods for subcases, nodes, elements, properties, loads, SPCs/MPCs, spoints, case control deck, etc.
 * automatic checks so you don't overwrite nodes, define negative non-structural mass, use a float for a node ID, etc.
 * INCLUDE file support
 * small/large/mixed field, tabs, and CSV formatted lines supported

## BDF Limitations
 * some card formats not supported (mixed tab & CSV, replication)
 * no option to write large field formatted cards
 * there's probably about 500 cards in Nastran, but the majority of the standard cards are supported

## OP2 Features
 * Multiple subcases
 * F06 Writer support for most results
 * extract results at specified times using setTransientTimes (good for large models)
 * Allows for only selected subcase results to be extracted (e.g. subcase 1 & 100, but not 2)

 * Static & Transient solution support (SOL 101, 144, 200, etc.)
   * Any result that has a SOL 101 table.  For example, displacement for buckling works, but modal displacements are not supported.  In general, if you use RESULT-TYPE(REAL/PHASE,SORT1)=ALL, you'll be fine.  SORT2 works most of the time as the OP2 is generally written in SORT1 format, but random results have problems.
 * Results (Static/Transient, Real, SORT1)
   * Displacement (real/complex)
   * Eigenvalue Order (real)
   * Eigenvectors (real/complex)
   * SPC/MPC Forces (real/complex)
   * Element Forces (real/complex)
   * Velocity (real/complex)
   * Acceleration (real/complex)
   * Temperature
   * Stress/Strain
     * Von Mises/Max Shear
     * Fiber/Curvature
   * Load Vector (real/complex)
   * Grid Point Force Balance
   * Some nonlinear stress support (CQUAD4, CTRIA3, CTETRA, CROD)

 * Linear Isotropic Elements (Stress/Strain)
   * CBAR, CBEAM, CROD, CONROD, CTUBE, CQUAD4, CTRIA3, CHEXA, CPENTA, CTETRA, CELASx, CSHEAR
 * Linear Composite Elements (Stress/Strain)
   * CQUAD4, CTRIA3
 * Nonlinear Stress
   * CQUAD4, CTRIA3, CROD, CONROD, CTUBE
 * Hyperelastic Stress
   * CQUAD4

## OP2 Limitations
 * only supports PARAM,POST,-1
 * Limited nonlinear and hyperelastic element support
