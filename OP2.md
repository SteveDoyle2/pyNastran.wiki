###### Usage of the Op2 Reader

# Introduction

This is how the version 0.6-0.7 OP2 reading software works.  See [Installation](https://github.com/SteveDoyle2/pyNastran/wiki/Installation) Guide for install instructions.

# v0.7 Features
 * multiple subcases
 * ability to set list of subcases to extract
 * extract specific times from a transient solution
 * static/transient/frequency/loadstep based results
   * displacements (real/complex)
   * temperature
   * eigenvectors (real/complex)
   * SPC/MPC Forces (real/complex)
   * linear stress/strain
      * real/complex spring (CELASi)
      * real/complex rod (CROD, CONROD, CTUBE)
      * real/complex bar (CBAR)
      * real/complex beam (CBEAM)
      * real/complex shear (CSHEAR)
      * real/complex bush (CBUSH, CBUSH1D)
      * real/complex plate (CQUAD4 bilinear, CQUAD4 centroidal, CTRIA3, CTRIA6, CQUAD8, CTRIAR, CQUADR)
        * maxShear/vonMises, fiberDistance/plateCurvature support
      * real/complex composite plate (CQUAD4 centroidal, CTRIA3, CTRIA6, CQUAD8, CTRIAR, CQUADR)
        * maxShear/vonMises support
      * real/complex solid elements (CTETRA, CPENTA, CHEXA)
   * nonlinear stress/strain
      * CQUAD4, CTRIA3, CROD, CONROD, CTUBE, CTETRA
   * element strain energy support (limited)
 * printing of most F06 tables

# New features in v0.7
 * Vectorization support
 * Superelement support
 * results limiting (e.g. get only CTETRA stress, but not CPENTA stress)
 * Reduced memory usage in F06 writing
 * Removal of memory hogging `__repr__` (print) messages in favor of an object summary
 * optional vectorization of data arrays to cut memory usage by ~75%
 
## Limitations
 * no SORT2 support (only SORT1)
   * most OP2 tables are written in SORT1 regardless of the BDF request
 * limited thermal support (only temperature)
 * no heat flux
 * no applied forces
 * limited nonlinear/hyperelastic element support (e.g. SOL 106, SOL 129)

## Upgrading from v0.6 to v0.7
Besides the instantiation and `model.read_op2(op2_filename)` vs. `model.readOP2()`, the important differences focus on object reorganization.  Objects have been split apart to make vectorization easier and minimize OP2 data members (e.g. not have one set of variables for vectorization and another set for non-vectorization).

Data members for non-vectorized objects are the same in v0.6 and v0.7.  This is largely just an issue of splitting objects to improve data extraction.

In order to take advantage of vectorization, your code will be need to be updated beyond just data object names.

|     v0.7      |   v0.6    |
:----------------:|:------------:
| **Rods** |
| crod_stress   | rodStress |
| conrod_stress |     -     |
| ctube_stress  |     -     |
| ctube_strain  | rodStrain |
| crod_strain   |     -     |
| conrod_strain |     -     |
|||
| **Bars** |
| cbar_stress  | barStress  |
| cbar_strain  | barStrain  |
| **Beams** |
| cbeam_stress | beamStress |
| cbeam_strain | beamStrain |
|||
| **Plates** |
| ctria3_stress | plateStress |
| ctria6_stress |      -      |
| ctriar_stress |      -      |
| cquad4_stress |      -      |
| cquad8_stress |      -      |
| cquadr_stress |      -      |
|||
| ctria3_strain | plateStrain |
| ctria6_strain |      -      |
| ctriar_strain |      -      |
| cquad4_strain |      -      |
| cquad8_strain |      -      |
| cquadr_strain |      -      |
|||
| **Composite Plates** |
| ctria3_composite_stress | compositePlateStress |
| ctria6_composite_stress |      -      |
| ctriar_composite_stress |      -      |
| cquad4_composite_stress |      -      |
| cquad8_composite_stress |      -      |
| cquadr_composite_stress |      -      |
|||
| ctria3_composite_strain | compositePlateStrain |
| ctria6_composite_strain |      -      |
| ctriar_composite_strain |      -      |
| cquad4_composite_strain |      -      |
| cquad8_composite_strain |      -      |
| cquadr_composite_strain |      -      |
|||
| **Solids** |
| ctetra_stress| solidStress  |
| cpenta_stress|      -       |
| chexa_stress |      -       |
|||
| ctetra_strain| solidStrain  |
| cpenta_strain|      -       |
| chexa_strain |      -       |
| **Shear** |
| cshear_stress | shearStress  |
| cshear_strain | shearStrain  |
| **Springs** |
| celas1_stress  | springStress  |
| celas2_stress  |      -        |
| celas3_stress  |      -        |
| celas4_stress  |      -        |
| celas1_strain  | springStrain  |
| celas2_strain  |      -        |
| celas3_strain  |      -        |
| celas4_strain  |      -        |
| **Bushing** |
| cbush_strain   | bushStress  |
| cbush1d_strain |      -      |
| cbush_strain   | bushStrain  |
| cbush1d_strain |      -      |



## Making an OP2
If you cant make an op2, check your bdf:
```
CEND
$ case control deck...
BEGIN BULK
$PARAM,POST,0      $ makes an xdb for Patran; doesn't work
PARAM,POST,-1      $ the line that makes a good op2
PARAM,POST,-2      $ makes an op2 that works in v0.7+
$NODES
GRID,1,0,1.,2.,3.
$ rest of bulk data deck
```

## Getting Started with the OP2 class
Before creating a script to use the OP2 class, you should test an op2 to verify that pyNastran will work on your model
On the command line type:
```
>>> test_op2 -f fem.op2 > test.out
>>> test_op2 -ft fem.op2 > test_vectorized.out
```
This will read the op2 and print an F06 of the OP2 results to `fem.test_op2.f06` (`fem.f06.out` in v0.6)

A sample output for a non-vectorized result is:
```
C:\work\pyNastran_v0.7\models\solid_bending>test_op2 solid_bending.op2

---stats for solid_bending.op2---
op2.displacements[1]
  type=RealDisplacement ngrids=72
  translations, rotations, gridTypes
  lsdvmns = [1]

op2.spcForces[1]
  type=RealSPCForces ngrids=72
  translations, rotations, gridTypes
  lsdvmns = [1]

op2.ctetra_stress[1]
  type=RealSolidStress nelements=186
  eType, cid, oxx, oyy, ozz, txy, tyz, txz, o1, o2, o3, ovmShear
  elementTypes: CTETRA4
  lsdvmns = [1]
```

A sample output for a vectorized result is:
```
C:\work\pyNastran_v0.7\models\solid_bending>test_op2 -t solid_bending.op2

---stats for solid_bending.op2---
op2.displacements[1]
  type=RealDisplacementArray nnodes=72
  data: [t1, t2, t3, r1, r2, r3] shape=[1, 72, 6] dtype=float32
  gridTypes
  lsdvmns = [1]

op2.spcForces[1]
  type=RealSPCForcesArray nnodes=72
  data: [t1, t2, t3, r1, r2, r3] shape=[1, 72, 6] dtype=float32
  gridTypes
  lsdvmns = [1]

op2.ctetra_stress[1]
  type=RealSolidStressArray nelements=186 nnodes=930
  nodes_per_element=5 (including centroid)
  eType, cid
  data: [1, nnodes, 10] where 10=[oxx, oyy, ozz, txy, tyz, txz, o1, o2, o3, von_mises]
  data.shape = (1, 930, 10)
  element types: CTETRA
  lsdvmns = [1]
```
All objects that are vectorized have a type of `___Array`, so `RealSolidStress` is not vectorized, while `RealSolidStressArray` is.

The statistics of the model may be queried using the `model.get_op2_stats()` method.

## test_op2 (v0.7)
In order to quickly test whether pyNastran can read an OP2, the `test_op2` script may be used.  The v0.7 options are:
```
>> F:\work\pyNastran\pyNastran_master\pyNastran>test_op2 --help

Usage:
test_op2 [-q] [-b] [-f] [-z] [-t] [-s <sub>] [-x <arg>]... OP2_FILENAME
  test_op2 -h | --help
  test_op2 -v | --version

Tests to see if an OP2 will work with pyNastran 0.7.0.

Positional Arguments:
  OP2_FILENAME         Path to OP2 file

Options:
  -b, --binarydebug    Dumps the OP2 as a readable text file (default=False)
  -q, --quiet          Suppresses debug messages (default=False)
  -f, --write_f06      Writes the f06 to fem.test_op2.f06 (default=True)
  -z, --is_mag_phase   F06 Writer writes Magnitude/Phase instead of
                       Real/Imaginary (still stores Real/Imag); (default=False)
  -s <sub>, --subcase  Specify one or more subcases to parse; (e.g. 2_5)
  -t, --vector         Vectorizes the results (default=True)
  -x <arg>, --exclude  Exclude specific results
  -h, --help           Show this help message and exit
  -v, --version        Show program's version number and exit
```

| Call | Description 
|-------|------------
| test_op2 fem.op2             | extracts non-vectorized results
| test_op2 -t fem.op2          | extracts non-vectorized results
| test_op2 -f fem.op2          | extracts non-vectorized results; writes fem.test_op2.f06
| test_op2 -ft fem.op2         | extracts vectorized results; writes fem.test_op2.f06
| test_op2 -b fem.op2          | saves an ASCII file of the OP2 data
| test_op2 -ftz fem.op2        | writes fem.test_op2.f06 with magnitude/phase
| test_op2 -f -x ctria3_stress | extracts all results, except ctria3_stress; writes fem.test_op2.f06
| test_op2 -f -x ctria3_stress -x cquad4_stress | extracts all results, except for ctria3_stress & cquad4_stress; writes fem.test_op2.f06
| test_op2 -f -s 2   | extracts subcase 2 results; writes fem.test_op2.f06
| test_op2 -f -s 2_5 | extracts subcase 2 and 5 results; writes fem.test_op2.f06

Options may be mixed and matched.  Also, the following statements are equivalent:
```
>>> test_op2 -f -t fem.op2
>>> test_op2 -ft fem.op2
>>> test_op2 -tf fem.op2
>>> test_op2 --write_f06 --vector fem.op2
```
Also, note the geometry writing options have been removed as geometry parsing support is poor.

## test_op2 (v0.6)
The v0.6 options are:
```
>>> test_op2 --help

usage: test_op2 [-h] [-q] [-g] [-w] [-f] [-v] op2FileName

Tests to see if an OP2 will work with pyNastran.

positional arguments:
  op2FileName     path to OP2 file

optional arguments:
  -h, --help      show this help message and exit
  -q, --quiet     Prints debug messages (default=True)
  -g, --geometry  Reads the OP2 for geometry, which can be written out
  -w, --writeBDF  Writes the bdf to fem.bdf.out
  -f, --writeF06  Writes the f06 to fem.f06.out
  -v, --version   show program version number and exits
```

## Using the OP2 Reader (v0.7)
```python
from pyNastran.op2.op2 import OP2

model = OP2(log=None, debug=False)
# the OP2 filename is loaded
# log is None (dummy logger) or a python logging module object
# see http://docs.python.org/library/logging.html
# debug=True prints error messages

# limits reading to subcase 100 & 204; be careful with SOL 200,
# it may ONLY has 1 subcase, despite analyzing 2 cases
model.set_subcases([100, 204])

# limits reading of transient results (good for large models)
# the nearest times will be found, if no time is close, the time will be skipped
times = {100:[0.1,0.2,0.3,1.0], 204:[] }  # 1:[]=all (just like setSubcases)
model.set_transient_times(times)

# reads a specified file
# vectorized=True reads the vectorized results when available and uses ~20% of the memory
# vectorized=False uses the v0.6 objects
model.read_op2(op2_filename, vectorized=False)

# limit the results that will be requested
# names correspond to output data variable (e.g. model.displacements) except for:
# - stress, strain, element_forces
# which all you to get all of a certain result type
model.set_results(['displacements', 'stress'])

# opens a GUI file dialog
model.read_op2(vectorized=True)

# write the f06
model.write_f06(f06_filename)
```

## Using the OP2 Reader (v0.6)
```python
from pyNastran.op2.op2 import OP2

model = OP2('fem.op2', makeGeom=False, debug=False, log=None)
# the OP2 filename is loaded
# makeGeom=True is required in order to write out the BDF
# debug=True prints error messages
# log is None (dummy logger) or a python logging module object
# see http://docs.python.org/library/logging.html

# limits reading to subcase 100 & 204; be careful with SOL 200,
# it may ONLY has 1 subcase, despite analyzing 2 cases
model.setSubcases([100, 204])

# limits reading of transient results (good for large models)
# the nearest times will be found, if no time is close, the time will be skipped
times = {100:[0.1,0.2,0.3,1.0], 204:[] }  # 1:[]=all (just like setSubcases)
model.setTransientTimes(times)

# read the OP2
model.readOP2()

# writes the bdf if makeGeom is True, otherwise the file is empty
model.writeBDFAsPatran('fem.bdf.out')

# print the results as an F06 (not supported across all results)
print model.writeF06(f06_filename)

# lets print the results
print model.printResults() # prints ALL results from ALL tables

# It prints the following formatted results
---ALL RESULTS---
iSubcase = 1
---DISPLACEMENTS---
nodeID   gridType         Dx         Dy         Dz         Rx         Ry         Rz 
1        G         1.523e-02 -1.641e-06 -2.276e-03          0          0          0 
2        G         1.530e-02          0 -2.300e-03          0          0          0 


iSubcase = 200
---DISPLACEMENTS---
nodeID   gridType         Dx         Dy         Dz         Rx         Ry         Rz 
1        G         1.523e-02 -1.641e-06 -2.276e-03          0          0          0 
2        G         1.530e-02          0 -2.300e-03          0          0          0 

iSubcase = 1
---CELASx STRESSES---
EID     eType     stress 
10001  CELAS1          0 
10002  CELAS2          0 

iSubcase = 200
---CELASx STRESSES---
EID     eType     stress 
10001  CELAS1          0 
10002  CELAS2          0 

iSubcase = 1
---CELASx STRAINS---
EID     eType     strains
10001  CELAS1          0 
10002  CELAS2          0 

iSubcase = 200
---CELASx STRAINS---
EID     eType     strains
10001  CELAS1          0 
10002  CELAS2          0 
```
## Static Table (Vectorized)
From `test_op2 -ft solid_bending.op2`, we have the following output...
```
C:\work\pyNastran_v0.7\models\solid_bending>test_op2 -t solid_bending.op2

---stats for solid_bending.op2---
op2.displacements[1]
  type=RealDisplacementArray nnodes=72
  data: [t1, t2, t3, r1, r2, r3] shape=[1, 72, 6] dtype=float32
  gridTypes
  lsdvmns = [1]

op2.spcForces[1]
  type=RealSPCForcesArray nnodes=72
  data: [t1, t2, t3, r1, r2, r3] shape=[1, 72, 6] dtype=float32
  gridTypes
  lsdvmns = [1]

op2.ctetra_stress[1]
  type=RealSolidStressArray nelements=186 nnodes=930
  nodes_per_element=5 (including centroid)
  eType, cid
  data: [1, nnodes, 10] where 10=[oxx, oyy, ozz, txy, tyz, txz, o1, o2, o3, von_mises]
  data.shape = (1, 930, 10)
  element types: CTETRA
  lsdvmns = [1]
```
The output gives most of the information a developer would need to use the OP2 objects.

We could also read this as:
```ptyhon
from pyNastran.op2.op2 import OP2

model = OP2()
model.read_op2(op2_filename)
isubcase = 1
subcase1_ctetra_stress = model.ctetra_stress[isubcase]
```
`op2.ctetra_stress[1]` indicates the `model` data member and the subcase ID.  Every vectorized object has a `self._times` member, and a `self.data` member.  The `solid_bending.op2` model has 1 "time" (it's a static result), with 186 elements and 5 nodes per element.  An output CTETRA4/10 element has 5 nodes (4 corner nodes + 1 centroid), so a total of `5*180` rows/nodes are in the matrix.  Additionally there are 10 results within `self.data`, and it has the shape of `[1, nnodes, 10]`.  The von Mises stress is the final column in `self.data`, so we can find the max von Mises stress for all the elements using:
```python
subcase1_ctetra_stress.data[0, :, 9].max()
```

If this was a dynamic (time, frequency, load step, etc.) result, we'd get the max von Mises stress at each time for the CTETRA elementsby typing:
```python
subcase1_ctetra_stress.data[itime, :, 9].max()
```

## Static Tables (Non-Vectorized)
All static tables follow this format, so if you can access results from this example, you can access results from any static table.  

```python
iSubcase = 1
---ISOTROPIC PLATE STRESS---
EID     eType   nodeID  iLayer  curvature        oxx        oyy        txy     majorP     minorP   maxShear 
110001 CQUAD4        C       1      -0.05     -17683      -7216      -9280      -1795     -23103      22260 
110001 CQUAD4        C       2       0.05     -17762      -7252      -9275      -1846     -23168      22302 
110002 CQUAD4        C       1      -0.05      -4872        750       -904        891      -5014       5514 
110002 CQUAD4        C       2       0.05      -4852        740       -907        883      -4996       5492 
110003 CQUAD4        C       1      -0.05      -1870       -362       -284       -310      -1922       1787 

# "C" for nodeID means Centroid.
# if nodeID was a number, that would refer to the actual node ID
# iLayer=1, 2 for an isotropic material means Z1/Z2 (Top Half/Bottom Half).


# lets print all the plate stress only (static loading only)
# and then print oxx and ovm (x-stress and von mises stress)
# you can use this instead to process the data (e.g. calculate margins)
# generally all tables follow this pattern
for isubcase, stress_case in model.plateStress.items():
    print stress_case
    for eid, oxx_nodes in sorted(stress_case.oxx.items()):
        eType = stress_case.eType[eid]
        for nid in sorted(oxx_nodes):
            for iLayer in range(len(stress_case.oxx[eid][nid])):
                fd    = stress_case.fiberCurvature[eid][nid][iLayer] # fiber/curvature
                oxx   = stress_case.oxx[eid][nid][iLayer]
                oyy   = stress_case.oyy[eid][nid][iLayer]
                txy   = stress_case.txy[eid][nid][iLayer]
                angle = stress_case.angle[eid][nid][iLayer]
                major = stress_case.majorP[eid][nid][iLayer]
                minor = stress_case.minorP[eid][nid][iLayer]
                ovm   = stress_case.ovmShear[eid][nid][iLayer] # VonMises/MaxShear


# To get ONLY plate stress for subcase 1:
stress_subcase1 = model.plateStress[1]

# to check if the results contains Von Mises Stress or max Shear Stress
# look at the printout or in code...
# NOTE:  this will be consistent across the entire subcase
is_von_mises = stressSubcase1.isVonMises() # returns True/False
is_max_shear = stressSubcase1.isMaxShear() # returns True/False

# to check if the results contains Fiber / Curvature (composites only)
# look at the printout or in code...
is_fiber = stressSubcase1.isFiberDistance() # returns True/False
is_curvature = stressSubcase1.isCurvature() # returns True/False

# we know by looking at the printout or by knowing what was run, but we
# can also query the object to find out if is transient stress or not; 
# this works for all result objects
is_transient = stressSubcase1.isTransient # returns True/False

```

## Transient Table (Non-Vectorized)
```python

# If stress looked like this instead...
---ISOTROPIC PLATE STRESS---
EID     eType   nodeID  iLayer  curvature        oxx        oyy        txy     majorP     minorP   maxShear 
dt = 0.0
11     CQUAD4        C       1     -0.025          0          0          0          0          0          0 
11     CQUAD4        C       2      0.025          0          0          0          0          0          0 
12     CQUAD4        C       1     -0.025          0          0          0          0          0          0 
12     CQUAD4        C       2      0.025          0          0          0          0          0          0 
dt = 0.0249999985099
11     CQUAD4        C       1     -0.025       7140      22854       -117      22855       7139      20252 
11     CQUAD4        C       2      0.025      -7140     -22854        117      -7139     -22855      20252 
12     CQUAD4        C       1     -0.025       7140      22854        117      22855       7139      20252 
12     CQUAD4        C       2      0.025      -7140     -22854       -117      -7139     -22855      20252 

# I'll use the transient version instead (print still works the same)
# only accessing the data changes
for isubcase, stress_case in model.plateStress.items():
    print stress_case
    for dt, oxxs in sorted(stress_case.oxx.items()):
        msg += '%s = %s\n' %(stress_case.dataCode['name'],dt)
        for eid, oxx_nodes in sorted(oxxs.items()):
            eType = stress_case.eType[eid]
            for nid in sorted(oxx_nodes):
                for iLayer in range(len(self.oxx[dt][eid][nid])):
                    fd    = stress_case.fiberCurvature[dt][eid][nid][iLayer]
                    oxx   = stress_case.oxx[   dt][eid][nid][iLayer]
                    oyy   = stress_case.oyy[   dt][eid][nid][iLayer]
                    txy   = stress_case.txy[   dt][eid][nid][iLayer]
                    angle = stress_case.angle[ dt][eid][nid][iLayer]
                    major = stress_case.majorP[dt][eid][nid][iLayer]
                    minor = stress_case.minorP[dt][eid][nid][iLayer]
                    ovm   = stress_case.ovmShear[dt][eid][nid][iLayer]

# NOTE:  dataCode contains important information about the case that
# was analyzed (e.g. loadSet, method, the name of the "transient"
# variable, etc.)
# valid transient variable names include:  None, freq, dt, loadStep



```
## More Result Tables (Non-Vectorized)
```python

iSubcase = 1
---COMPOSITE PLATE STRESS---
EID       eType   iLayer        o11        o22        t12        t1z        t2z  oVonMises 
1001    QUAD4LC        1       1729       1273        667          0          0        705 
1211    TRIA3LC       20      -5397      -1694      -1453          0          0       2353 

## for a QUAD4LC, the stress only exists at the center of the element

iSubcase = 1
---COMPOSITE PLATE STAIN---
EID       eType   iLayer        e11        e22        e12        e1z        e2z  eVonMises 
1001    QUAD4LC        1    0.00011   9.19e-05   6.02e-05          0          0   6.28e-05 

iSubcase = 1
---COMPOSITE PLATE STAIN---
EID       eType   iLayer        e11        e22        e12        e1z        e2z  eMaxShear 
1001    QUAD4LC        1    0.00011   9.19e-05   6.02e-05          0          0   6.28e-05 

# note that in the top first composite strain example, eVonMises is
# used, while in the second eMaxShear is used.  isVonMises() will 
# evaluate to False

iSubcase = 1
---BAR STRAIN---
EID       eType         e1         e2         e3         e4      Axial       eMax       eMin 
22052      CBAR   -0.00062    0.00017   0.000534  -0.000583  -0.000525   8.99e-06   -0.00114 
                  -0.00115   0.000809   0.000555   -0.00118              0.000284    -0.0017 
iSubcase = 1
---BAR STRESS---
EID     eType     s1     s2     s3     s4  Axial   sMax   sMin 
22052    CBAR  -6383   1754   5502  -6008  -5409     92 -11793 
              -11870   8336   5718 -12132          2927 -17542 

iSubcase = 1
---APPLIED LOADS---
nodeID   eID        source         Fx         Fy         Fz         Mx         My         Mz 
----------------------------------------------------------------------------------------------------
1        1        HEXA         28.956      5.041   2576.704          0          0          0 
1        6        QUAD4        22.757     -3.334  -1276.954      0.007     -0.074      0.624 
1        10       TRIA3       -37.645     -1.545    -14.417      0.685      0.038     -1.486 
1        11       TRIA3       -14.068     -0.163  -1285.333     -0.692      0.036      0.862 
1        =        *TOTALS*          0          0          0          0          0          0 
----------------------------------------------------------------------------------------------------

iSubcase = 1
---EIGENVECTORS---
-eigenvalues-
0  1.000000
1  3.000000

eigenvalueReal = 1.000000
nodeID   GridType         Tx         Ty         Tz         Rx         Ry         Rz 
100000          G          0          0          0          0          0          0 
100001          L          0          0          0          0          0          0 
101             S  -0.000399          0          0          0          0          0 

eigenvalueReal = 3.000000
nodeID   GridType         Tx         Ty         Tz         Rx         Ry         Rz 
100000          G          0          0          0          0          0          0 
100001          L          0          0          0          0          0          0 
101             S  -0.000399          0          0          0          0          0 

iSubcase = 1
---TRANSIENT TEMPERATURE---
NodeID     GridType Temperature
dt = 0
         1        S        110
         2        S        110
         3        S        110
dt = 110
         1        S    112.945
         2        S    110.147
         3        S    109.838


iSubcase = 1
---BEAM STRESSES---
EID     eType    NID    xxb      sMax       sMin MS_tension MS_compression 
1       CBEAM      1 0.00    -249940    -249940          0          0 
1       CBEAM      3 1.00     499251     499251          0          0 


iSubcase = 2
---TRANSIENT DISPLACEMENTS---
NodeID   GridType         Dx         Dy         Dz         Rx         Ry         Rz 
lftsfq = 1.0
1        G                 0          0          0          0          0          0 
2        G                 0          0          0          0          0          0 
3        G                 0          0          0          0          0          0 

iSubcase = 1
---TRANSIENT DISPLACEMENTS---
NodeID   GridType         Dx         Dy         Dz         Rx         Ry         Rz 
dt = 0
1        G                 0          0          0          0          0          0 
2        G                 0          0          0          0          0          0 
3        G                 0          0          0          0          0          0 

# NOTE the difference in the variable names (dt vs lftsfq)
```


## Table Data (Non-Vectorized)

Static Tables
 * Temperature
 * Displacement
 * Strain Energy Density
 * Applied Loads Summary
 * Stress/Strain (rod-type, bar-type, beam-type, compositeShell-type, shell-type, solid-type)


Transient Tables
 * Temperature
 * Displacement
 * Eigenvectors
 * Strain Energy Density
 * Applied Loads Summary
 * Stress/Strain (rod-type, bar-type, beam-type, compositeShell-type, shell-type, solid-type)

The tables are organized into cascading dictionaries with the final value being a float unless otherwise noted.  

### Notes
 * In order to get the static table, drop the **[dt]** term from the transient table. 
 * The actual name of dt can be found by extracting the object.dataCode['name'] string.
 * eType means element Type
 * eid means element ID
 * nid means node ID

Possible values of gridType include:
 * G (GRID)
 * S (SPOINT)
 * L (Rigid Element Point - not 100% sure)

The list of data members in the various results:
```

 * Temperature
    * gridType[nid]
    * T[dt][nid]

 * Displacement / Velocity / Acceleration / SPC Forces / MPC Forces (Real)
   * gridType[nid]
   * translations[dt][nid]
     * numpy array of length 3
   * rotations[dt][nid]
     * numpy array of length 3

 * Displacement / SPC Forces / MPC Forces (Complex)
   * gridType[nid]
   * translations[dt][nid]
     * numpy array of length 6
   * rotations[dt][nid]
     * numpy array of length 6

 * Real Eigenvalue Order
   * extractionOrder[modeNum]
   * eigenvalues[modeNum]
   * radians[modeNum]
   * cycles[modeNum]
   * generalizedMass[modeNum]
   * generalizedStiffness[modeNum]

 * Eigenvectors
   * gridType[nid]
   * displacements[dt][nid]
     * numpy array of length 3
   * rotations[dt][nid]
     * numpy array of length 3

 * Complex Eigenvectors
   * gridType[nid]
   * translations[dt][nid]
     * numpy array of length 6
   * rotations[dt][nid]
     * numpy array of length 6

 * Strain Energy Density
    * energy[dt][eid]
    * percent[dt][eid]
    * density[dt][eid]

 * Applied Loads Summary
    * eids[dt][nid][iLoad]
      * iLoad represents a list
    * source[dt][nid][iLoad]
    * forces[dt][nid][iLoad]
      * numpy array of length 3
    * moments[dt][nid][iLoad]
      * numpy array of length 3

 * Stress/Strain
   * rod-type
     * eType[eid]
     * axial[dt][eid]
     * torsion[dt][eid]
     * MS_axial[dt][eid]
     * MS_torsion[dt][eid]

   * bar-type (replace "s" for "e" for strain)
     * eType[eid]
     * s1[dt][eid][iPoint]
       * NOTE:  iPoint is a length=2 list of points A and B of the bar
     * s2[dt][eid][iPoint]
     * s3[dt][eid][iPoint]
     * s4[dt][eid][iPoint]
     * axial[dt][eid]
     * smax[dt][eid][iPoint]
     * smin[dt][eid][iPoint]

   * beam-type (replace "s" with "e" when dealing with strain)
     * eType[eid]
     * xxb[dt][eid][iPoint]
       * NOTE:  iPoint is a variable length list of the number of points along the beam
     * grids[dt][eid][iPoint]
     * smax[dt][eid][iPoint]
     * smin[dt][eid][iPoint]
     * MS_tension[dt][eid][iPoint]
     * MS_compression[dt][eid][iPoint]

   * compositePlate-type (replace "e" with "o" and "t" for strain)
      * eType[eid]
      * o11[dt][eid][iLayer]
        * NOTE: iLayer is a variable length list depending on the number of plies
      * o22[dt][eid][iLayer]
      * t12[dt][eid][iLayer]
      * t1z[dt][eid][iLayer]
      * t2z[dt][eid][iLayer]
      * angle[dt][eid][iLayer]
      * majorP[dt][eid][iLayer]
      * minorP[dt][eid][iLayer]
      * ovmShear[dt][eid][iLayer]

   * plate-type
     * NOTE:  same as compositePlate-type, but 1 added parameter
     * fiberCurvature[dt][eid][iLayer]
      * iLayer refers to Z_1 or Z_2

   * solid-type (same rule for strain as compositePlate-type)
      * eType[eid]
      * oxx[dt][eid][nid]
      * oyy[dt][eid][nid]
      * ozz[dt][eid][nid]
      * txy[dt][eid][nid]
      * tyz[dt][eid][nid]
      * txz[dt][eid][nid]
      * ovmShear[dt][eid][nid]
```

## Results Table
The following tables are supported, unless otherwise stated.

 Result Type | BDF Line | F06/OP2 Table
 ----------- | -------- | --------------
 Displacement       | DISPLACEMENT=ALL  | OUG 
 Velocity           | VELOCITY=ALL      | OUG 
 Acceleration       | ACCELERATION=ALL  | OUG  
 Eigenvector        | DISPLACEMENT/VECTOR=ALL  | OUG 
 Temperature        | THERMAL=ALL       | OUG 
 Eigenvalue Order   | ESE=ALL           | LAMA
 SPC Forces         | SPCFORCES=ALL     | OQG 
 MPC Forces         | MPCFORCES=ALL     | OQG 
 Grid Point Forces  | GPFORCE=ALL       | OGF 
 Applied Forces     | ???               | OGP 
 Load Vector        | ???               | OGP 
 Stress             | STRESS=ALL        | OES 
 Strain             | STRAIN=ALL        | OES 
 Element Strain Energy | ESE=ALL ???    | OEE  
 Forces             | FORCE/ELFORCE=ALL | OEF (not supported)
 Heat Flux          | FLUX=ALL          | OEF (not supported) 

# v0.8-dev

This section is a work in progress.

## v0.8 Features
 - full OP2 vectorization (almost done)
 - Much improved NX Nastran support
 - support for some SORT2 tables
 - Much, much faster read speed (~20x...could need to test)
 - better handling of optimization tables
 - proper handling of `DISP=ALL` instead of just `DISP(PLOT,SORT1,REAL)=ALL`
 - **non-vectorized support has been removed** because vectorized reading is so much faster.  Note that some v0.7 objects were not vectorized and these will are updated in v0.8

## test_op2 (v0.8-dev)
In order to quickly test whether pyNastran can read an OP2, the `test_op2` script may be used.  The v0.7 options are:
```
>> F:\work\pyNastran\pyNastran_master\pyNastran>test_op2 --help

Usage:
test_op2 [-q] [-b] [-c] [-g] [-w] [-f] [-o] [-z] [-w] [-s <sub>] [-x <arg>]... OP2_FILENAME
  test_op2 -h | --help
  test_op2 -v | --version

Tests to see if an OP2 will work with pyNastran 0.8.0

Positional Arguments:
  OP2_FILENAME         Path to OP2 file

Options:
  -b, --binarydebug     Dumps the OP2 as a readable text file
  -c, --disablecompare  Doesn't do a validation of the vectorized result
  -q, --quiet           Suppresses debug messages [default: False]
  -f, --write_f06       Writes the f06 to fem.test_op2.f06
  -z, --is_mag_phase    F06 Writer writes Magnitude/Phase instead of
                        Real/Imaginary (still stores Real/Imag); [default: False]
  -s <sub>, --subcase   Specify one or more subcases to parse; (e.g. 2_5)
  -w, --is_sort2        Sets the F06 transient to SORT2
  -x <arg>, --exclude   Exclude specific results
  -h, --help            Show this help message and exit
  -v, --version         Show program's version number and exit


Options:
  -b, --binarydebug    Dumps the OP2 as a readable text file (default=False)
  -q, --quiet          Suppresses debug messages (default=False)
  -f, --write_f06      Writes the f06 to fem.test_op2.f06 (default=True)
  -z, --is_mag_phase   F06 Writer writes Magnitude/Phase instead of
                       Real/Imaginary (still stores Real/Imag); (default=False)
  -s <sub>, --subcase  Specify one or more subcases to parse; (e.g. 2_5)
  -x <arg>, --exclude  Exclude specific results
  -h, --help           Show this help message and exit
  -v, --version        Show program's version number and exit
```

| Call | Description 
|-------|------------
| test_op2 fem.op2             | extracts results
| test_op2 -t fem.op2          | extracts results
| test_op2 -f fem.op2          | extracts results; writes fem.test_op2.f06
| test_op2 -ft fem.op2         | extracts results; writes fem.test_op2.f06
| test_op2 -b fem.op2          | saves an ASCII file of the OP2 data
| test_op2 -fz fem.op2         | writes fem.test_op2.f06 with magnitude/phase
| test_op2 -f -x ctria3_stress | extracts all results, except ctria3_stress; writes fem.test_op2.f06
| test_op2 -f -x ctria3_stress -x cquad4_stress | extracts all results, except for ctria3_stress & cquad4_stress; writes fem.test_op2.f06
| test_op2 -f -s 2   | extracts subcase 2 results; writes fem.test_op2.f06
| test_op2 -f -s 2_5 | extracts subcase 2 and 5 results; writes fem.test_op2.f06

Options may be mixed and matched.  Also, the following statements are equivalent:
```
>>> test_op2 -fzw fem.op2
>>> test_op2 -zwf fem.op2
>>> test_op2 -fzw fem.op2
>>> test_op2 --write_f06 --is_mag_phase --is_sort2 fem.op2
```
Also, note
 - the geometry writing options have been removed as geometry parsing support is poor
 - the `-c` option is for test validation.  The default `test_op2` without the `-c` reads the OP2 twice.  The `-c` option will give you the speed you'll see with your own code.