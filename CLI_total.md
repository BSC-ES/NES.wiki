# total

Print one global sum per data variable, followed by its original units. Available in NES 1.3.7 (2026-10-19).

```bash
nes total -i input.nc
nes total -i input.nc -l NOx CO
nes total --input_file input.nc --var_list NOx CO
```

| Argument | Meaning |
| --- | --- |
| `-i`, `--input_file` | Required input NetCDF file |
| `-l`, `--var_list` | Optional space-separated variable list; defaults to all NES data variables |

Example output (values and units depend on the input):

```text
NOx: 125.0 kg
CO: 250.0 kg
```

The sum includes every time step, vertical level and grid cell. NaNs and masked values are ignored by the NES global reduction. This is a direct sum: no cell-area weighting, time integration or unit conversion is performed. Units are copied from variable metadata; absent units print as `unknown units`, and an empty units attribute remains empty. Coordinate and geometry variables managed separately by NES are not included.

Explicitly requested variables must exist among the NES data variables; otherwise the command fails rather than silently omitting them.

MPI execution combines contributions from all ranks and prints each result once, on rank zero:

```bash
mpirun -np 4 nes total -i input.nc -l NOx CO
```

Use `nes total --help` to inspect the command options. The global `--no-log` option goes before the subcommand: `nes --no-log total -i input.nc`.
