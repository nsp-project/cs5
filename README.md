# CiudadSim5 (CS5): Traffic Assignment Toolbox for nsp

Traffic assignment: computation of Wardrop equilibria.

| | |
|---|---|
| **Version** | 5 |
| **License** | LGPL |
| **Availability** | This version works with nsp |
| **Project** | Inria METALAU |
| **Authors** | Pablo Lotito, Elina Mancinelli, Jean-Pierre Quadrat, L. Wynter |

## Contents

- [Installation](#installation)
- [Loading](#loading)
- [Documentation](#documentation)
- [Improvements and modifications](#improvements-and-modifications)
- [Troubleshooting](#troubleshooting)
- [Contact](#contact)

## Installation

You need a working nsp, a C compiler and `make`.

Get the sources and build the toolbox from its top directory:

```sh
git clone https://github.com/nsp-project/cs5.git
cd cs5
nsp -e "exec('builder.sce');quit"
```

This compiles the C interface in `src` and the macros in `macros`. It also writes
`Path.incl`, which records where nsp is installed. Once this file exists, running
`make` in the same directory rebuilds the toolbox.

## Loading

In nsp, execute the loader, giving its path:

```scilab
exec('/path/to/cs5/loader.sce')
```

The message `CiudadSim toolbox loaded` is then displayed.

As a first example, load the Braess network and compute its traffic assignment:

```scilab
global %net
%net = TrafficExample("Braess");
TrafficAssig();   // compute the assignment
ShowLinks();      // print the results on the links
ShowNet();        // draw the network
```

More examples ("Sioux Falls", "Steenbrink", "Diamond", etc.) are used in
[`tests/test.sce`](tests/test.sce).

## Documentation

All the functions are documented in the [`man`](man) directory, in HTML
(`man/*.htm`) with their XML sources. Start with
[`man/IntroTrfAsg.htm`](man/IntroTrfAsg.htm).

## Improvements and modifications

- A set of compatible Metanet macros is now provided with the toolbox. Some new
  `edit_graph` macros are incompatible with the ones used by CiudadSim, so they
  are overwritten. To restore them, start a fresh ScicosLab session.
- The new version works with `edit_graph` instead of SCIGRAPH.
- The speed of the FW and DSD algorithms has been improved.
- New algorithms are provided (logit-type algorithms and NewtArc).
- The highest-level functions no longer take the argument `net`: a global
  NetList variable `%net` now contains all the information.
- The NetList has more fields (name of the algorithm used, precision, etc.).
- The variable `ben`, which describes how the algorithm worked, has been changed
  and unified across the algorithms.

## Troubleshooting

If the toolbox fails to build or to load, for instance after updating or moving
nsp, rebuild it from scratch. In the toolbox directory:

```sh
make distclean
nsp -e "exec('builder.sce');quit"
```

Then start a new nsp session and load the toolbox again.

If the builder answers `please do not rebuild a shared library while it is linked`,
the toolbox is already loaded in the current session: run it in a new one.

## Contact

For problems, comments, etc., send mail to:

- <jpquadrat@free.fr>
- <plotito@exa.unicen.edu.ar>
