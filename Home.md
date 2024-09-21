# cmptools

Python tools for Computational Materials Physics simulations

_cmptools_ package contains several utility applications useful for computational materials physics simulations.

## Apps

* [makemol.py](#makemol) : Molecule/Crystal editor. It can create a new crystal or modify existing ones. Most versatile tool using a XML control file that contains series of commands.

* [[convert-format.py]] : Convert the format of a crystal file.

# makemol.py {#makemol}

Molecule/Crystal editor. It can create a new crystal or modify existing ones. Most versatile tool using a XML control file that contains series of commands.

usage: `makemol.py <control-file>`

## Crystal/molecule file formats

cmptools use the following file formats:

* msf : The native crystal file format for cmptools. Uses the XML format.
* vasp : The format used by VASP package. 
