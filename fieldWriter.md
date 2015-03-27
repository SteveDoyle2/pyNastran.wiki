###### How to use fieldWriter

## Introduction

`fieldWriter.py`, `fieldWriter_16.py` and `field_writer_double.py` are convenient module that allow you to write 8-character/16-character/16-character double precision Nastran BDF cards without having to worry about formatting.  You'll get the highest precision possible without having to worry about if the value should be written as a float or in scientific notation.  It will also write values in as little space as possible, so 1.01000 will be written as 1.01.  Most BDF cards in pyNastran use the methods following methods.

Lets say you want to write a CQUAD4 card
```python
# helps to avoid errors
card = "CQUAD4,%i,%i,%i,%i,%i\n" % (eid, n1, n2, n3, n4)
print card
```
or
```python
# easier to read
card = "CQUAD4  %8i%8i%8i%8i%8i\n" % (eid, n1, n2, n3, n4)
print card
```
That was easy because a CQUAD4 has integer fields.  The second method is preferred because the first results in messy BDFs.


Lets say you want to write a GRID card
```python
card = "GRID    %8i%8i%8f%8f%8f\n" % (nid, cp, x, y, z)
print card
```
This will work in 90% of cases, but has problems when values are large or small.  You can overbound the 8-character field, which will lead to crashes when running Nastran.

Switching to the most robust method.
```python
card = "GRID    %8i%8i%8.1e%8.1e%8.1e\n" % (nid, cp, x, y, z)
print card
```
can lose 4+ digits of precision for reasonably sized floats.  The following table shows the ideal float for 8-character fields.

|  %e Exponential  |  Nastran Exponential  |  Ideal Float  |   Ideal      
:-----------------:|:---------------------:|:-------------:|:-----------:
|   `1.23E+01`     |   `1.2345+1`          |   `12.34567`  |  `12.34567` 
|   `-1.2E+00`     |   `-1.234-0`          |   `-1.23456`  |  `-1.23456` 
|   `-1.2E-03`     |   `-1.234-3`          |   `-.000123`  |  `-1.234-3` 

pyNastran prefers float values over hard to read exponential notation.

## Version 0.7
Try it this way:
```python
## v0.6 (deprecated in v0.7)
from pyNastran.bdf.fieldWriter import print_card_8
fields = ['GRID', nid, cp, x, y, z]
card = print_card_8(fields)
```

What about blank fields?
```python
fields = ['GRID', nid, '', x, y, z]
card = print_card_8(fields)
```
or
```python
fields = ['GRID', nid, None, x, y, z]
card = print_card_8(fields)
```

Writing the fields gets even harder if you try to write a multi-line card.  You have to worry about the leading spaces on the 2nd line.  In pyNastran, the `print_card_8` method does it for you:
```python
# error prone way
card  = 'CHEXA   %8i%8i%8i%8i%8i%8i%8i%8i\n' % (eid, pid, n1, n2, n3, n4, n5, n6)
card += '        %8i%8i\n'                   % (n7, n8)

# the return lines are added automatically
fields = ['CHEXA', eid, pid, n1, n2, n3, n4, n5, n6, n7, n8]
card = print_card_8(fields)
```

New to `v0.7` is the `print_card_16` and `print_card_double` methods.  You need to be careful about using `print_card_double` because only specific cards (e.g. `GRID`, `COORDx`, `FORCE`/`MOMENT`/`LOAD`, `TABLEx`, and `DMIx`) cards support it.  Elements, materials and other cards do not.

For example,

```python
from pyNastran.bdf.fieldWriter import print_card_8
from pyNastran.bdf.fieldWriter16 import print_card_16
from pyNastran.bdf.field_writer_double import print_card_double

fields = ['GRID', nid, cp, x, y, z]
card = print_card_8(fields)
card = print_card_16(fields)
card = print_card_double(fields)
```
will print the 3 variants.

## Version 0.6

Version 0.6 doesn't support `print_card_16` or `print_card_double`, but does support `printCard`, which is a deprecated method that calls `print_card_8` in `v0.7`.