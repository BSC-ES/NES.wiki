# NES Wiki

[![Software DOI](https://img.shields.io/badge/Software_DOI-10.5281%2Fzenodo.24716144-blue)](https://doi.org/10.5281/zenodo.24716144)
[![Latest release](https://img.shields.io/github/v/release/BSC-ES/NES?label=Latest%20release)](https://github.com/BSC-ES/NES/releases)
[![PyPI version](https://img.shields.io/pypi/v/nes)](https://pypi.org/project/NES/)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

**NES (NetCDF for Earth Science)** is an open-source Python library developed at the Barcelona Supercomputing Center for reading, writing and processing Earth science datasets in serial and parallel.

## Table of Contents

- [Description](#description)
- [Availability](#availability)
- [Support](#support)
- [Resources](#resources)
- [Contact persons](#contact-persons)
- [User documentation](#user-documentation)
- [Developer documentation](#developer-documentation)

---

## Description

NES uses MPI domain decomposition along the X, Y or time axis. Its Python interface supports:

- Reading NetCDF metadata lazily and loading selected variables.
- Creating regular, global, MONARCH global, rotated, nested rotated, LCC, Mercator and point datasets.
- Horizontal nearest-neighbour and conservative interpolation, and vertical interpolation.
- Daily statistics, rolling means and global reductions.
- Native and model-specific NetCDF writing, incremental writing and latitude-longitude GRIB2 export.
- Shapefile creation, spatial joins, geometry areas and MBTiles export through Python.

The [user guide](UserGuide) describes these workflows and the available command-line tools.

## Availability

- **License:** Apache License 2.0 ([LICENSE](https://github.com/BSC-ES/NES/blob/releases/LICENSE))
- **Zenodo Concept DOI** (all versions): [10.5281/zenodo.24716144](https://doi.org/10.5281/zenodo.24716144)

The [installation guide](NES_Installation_Makefile) describes the MPI-enabled environment provided by the project Makefile.

## How to cite

If you use **NES** in your research, please cite the software release:

```text
Tena Medina, C., Gehlen, J., Rizza, L., Vilanova, A., & Piñero-Megías, C. (2026).
NES - NetCDF for Earth Science [Computer software]. Zenodo.
https://doi.org/10.5281/zenodo.24716144
```

## Support

If an issue occurs, report it through the [source repository](https://github.com/BSC-ES/NES), including the NES version, command or script, MPI process count and relevant error output.

## Resources

- [Source code](https://github.com/BSC-ES/NES)
- [Python package](https://pypi.org/project/nes/)
- [Change log](https://github.com/BSC-ES/NES/blob/releases/CHANGELOG.md)

## Contact persons

Code developed by [Barcelona Supercomputing Centre](https://www.bsc.es/) (BSC-CNS).

- [Carles Tena](https://www.bsc.es/tena-carles) — carles.tena@bsc.es
- [Alba Vilanova](https://www.bsc.es/vilanova-cortezon-alba) — alba.vilanova@bsc.es
- [Carmen Piñero](https://www.bsc.es/pinero-megias-carmen) — carmen.pinero@bsc.es
- [Luca Rizza](https://www.bsc.es/rizza-luca) — luca.rizza@bsc.es

## User documentation

- [How to install](NES_Installation_Makefile)
- [User guide and command-line tools](UserGuide)
- [Short examples](short_examples)
- [Tutorials](Tutorials)
- [Reading, creation and parallel execution](Reading_and_Creation)
- [Output formats and incremental writing](Output_Formats)
- [Statistics and grid transformations](Data_Operations)
- [Metadata and geometry](Metadata_and_Geometry)
- [MBTiles](MBTiles)

---

## Developer documentation

- [Development](Development)
- [Add a CLI command](HowTo_Console_Line_Interface)
- [Contribute](Contribute)
- [FAQ](FAQ)
