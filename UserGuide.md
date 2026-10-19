# NES User Guide

This guide groups the Python workflows and command-line utilities available in NES. Start with [installation](NES_Installation_Makefile) and [short examples](short_examples), then choose the relevant workflow below.

## Table of Contents

- [Command-Line Interface](#command-line-interface)
- [Python workflows](#python-workflows)

---

## Command-Line Interface

The NES CLI allows you to run core operations such as reordering longitudes and checking data directly from the command line. Once NES is installed, the `nes` command becomes available in your terminal.

The following commands are registered in NES 1.3.7:

| Command | Description |
| --- | --- |
| [`check`](CLI_checker) | Check for NaN and Inf values in a NetCDF file |
| [`reorder`](CLI_reorder) | Convert longitudes from \[0, 360\] to \[-180, 180\] |
| [`nc2geostructure`](CLI_nc2geostructure) | Convert a NetCDF to a geostructure (GeoJSON, Shapefile) |
| [`nc2rline`](CLI_nc2rline) | Convert a NetCDF into RLINE format |
| [`check_min_max`](CLI_var_min_max) | Check validity of minimum and maximum values for a variable of a NetCDF |
| [`plot`](CLI_plot) | Generate a variety of plots for visualization purposes for a certain NetCDF variable |
| [`mask`](CLI_mask) | Compute the **applied mask** to a NetCDF file and write the result to a new NetCDF file. |
| [`diff`](CLI_diff) | Compute signed differences: comparison minus baseline |
| [`diffper`](CLI_diffper) | Compute percentage differences relative to a baseline |
| [`total`](CLI_total) | Print global variable sums and their original units |
| [`gridarea`](CLI_gridarea) | Calculate grid cell areas and write a NetCDF |
| [`interpolate`](CLI_interpolate) | Experimental registration; current CLI handler is not operational |

## Python workflows

- [Reading, creation and parallel execution](Reading_and_Creation)
- [Output formats and incremental writing](Output_Formats)
- [Statistics and grid transformations](Data_Operations)
- [Metadata and geometry](Metadata_and_Geometry)
- [MBTiles through Python](MBTiles)

The `nc2mbtiles` CLI registration is disabled in this version. See [its status](CLI_nc2mbtiles).

- [How to create your own functionality](HowTo_Console_Line_Interface)

To list all available subcommands:

```bash
nes -h
```

or

```bash
nes --help
```

To see help for a specific subcommand:

```bash
nes <subcommand> -h
```

For example:

```bash
nes check -h
nes reorder -h
```
