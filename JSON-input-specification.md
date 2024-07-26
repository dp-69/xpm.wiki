# JSON specification for [`xpm`](https://github.com/dp-69/xpm) input

Paragraph indent resembles the nesting levels in the JSON input file.

This file has been automatically generated from a machine-readable [JSON schema](https://raw.githubusercontent.com/dp-69/xpm/main/files/xpm.schema.json).

## `image` : object
Image properties.

- `path` : string<br/>
&ensp;&ensp;&ensp;Path to an 8-bit uncompressed image.

- `size` : int[3]<br/>
&ensp;&ensp;&ensp;Voxel count in 3 dimensions.

- `resolution` : real<br/>
&ensp;&ensp;&ensp;Side length of a voxel, m.

- `phase` : object

  - `void` : int<br/>
&ensp;&ensp;&ensp;Value for void voxels, must be 0.

  - `solid` : int<br/>
&ensp;&ensp;&ensp;Value for solid voxels.

## `macro` : object
Macroscopic network properties.

- `contact_angle` : real<br/>
&ensp;&ensp;&ensp;Contact angle, deg.<br/>
&ensp;&ensp;&ensp;*default* : `0`

- `trans_multiplier` : real<br/>
&ensp;&ensp;&ensp;Transmissibility multiplier.<br/>
&ensp;&ensp;&ensp;*default* : `1`

## `darcy` : array
Array of darcy properties per under-resolved image value.

- `value` : int<br/>
&ensp;&ensp;&ensp;Value of the underlying under-resolved phase.

- `poro` : real<br/>
&ensp;&ensp;&ensp;Porosity, frac.

- `perm` : real<br/>
&ensp;&ensp;&ensp;Permeability, mD.

- `cap_press` : array[2]<br/>
&ensp;&ensp;&ensp;Capillary pressure curves, Pa (one data table per flooding cycle).

- `rel_perm` : array[2]<br/>
&ensp;&ensp;&ensp;Relative permeability curves (array of two data tables per flooding cycle).

- `rgb` : int[3]<br/>
&ensp;&ensp;&ensp;Color in RGB format.

- `file` : string<br/>
&ensp;&ensp;&ensp;Path to an external JSON file that contains relevant darcy properties. 

> Acceptable data table format is `[[x1, y1], [x2, y2], ...]` or `[x1, y1, x2, y2, ...]` where `x(i)` < `x(i+1)`.

## `solver` : object
Linear solver properties.

- `cache` : object<br/>
&ensp;&ensp;&ensp;Caching of pressure solutions.

  - `use` : bool<br/>
&ensp;&ensp;&ensp;*default* : `false`

  - `save` : bool<br/>
&ensp;&ensp;&ensp;*default* : `false`

- `decomposition` : int[3]<br/>
&ensp;&ensp;&ensp;Volume decomposition in 3 dimensions. MPI processor count is the product of 3 components.

- `tolerance` : real<br/>
&ensp;&ensp;&ensp;The convergence tolerance.<br/>
&ensp;&ensp;&ensp;*default* : `1.00e-6`

- `max_iterations` : int<br/>
&ensp;&ensp;&ensp;Maximum number of iterations.<br/>
&ensp;&ensp;&ensp;*default* : `100`

- `print_level` : int<br/>
&ensp;&ensp;&ensp;Requests automatic printing of setup and solve information.<br/>
&ensp;&ensp;&ensp;0 : no printout<br/>
&ensp;&ensp;&ensp;1 : print setup information<br/>
&ensp;&ensp;&ensp;2 : print solve information<br/>
&ensp;&ensp;&ensp;3 : print both setup and solve information<br/>
&ensp;&ensp;&ensp;*default* : `0`

- `aggressive_number_of_levels` : int<br/>
&ensp;&ensp;&ensp;Defines the number of levels of aggressive coarsening.<br/>
&ensp;&ensp;&ensp;*default* : `0`

## `report` : object
Reporting properties.

- `display` : string<br/>
&ensp;&ensp;&ensp;Display property of the 3D view.<br/>
&ensp;&ensp;&ensp;*values* : `"pressure"` | `"saturation"` | `"permeability"` | `"phase"` | `"velem"` | `"decomposition"`

- `invasion_percolation` : bool<br/>
&ensp;&ensp;&ensp;Simulate invasion percolation.<br/>
&ensp;&ensp;&ensp;*default* : `false`

- `occupancy_images` : bool<br/>
&ensp;&ensp;&ensp;Write 3D image files for different occupancies.<br/>
&ensp;&ensp;&ensp;*default* : `false`

- `capillary_pressure_sw_step` : real<br/>
&ensp;&ensp;&ensp;Sw step in capillary pressure curves.<br/>
&ensp;&ensp;&ensp;*default* : `0.05`

- `relative_permeability_sw_step` : real<br/>
&ensp;&ensp;&ensp;Sw step in relative permeability curves.<br/>
&ensp;&ensp;&ensp;*default* : `0.075`

# Examples

## Two-phase image
```json
{
  "$schema": "https://raw.githubusercontent.com/dp-69/xpm/main/files/xpm.schema.json",
  "image": {
    "path": "EstailladesNano-v0s255_335x335x503_0p032um.raw",
    "size": [335, 335, 503],
    "resolution": 32.0e-9,
    "phase": {
      "void": 0,
      "solid": 255
    }  
  },
  "macro" : {
    "trans_multiplier": 1,
    "contact_angle" : 59
  },
  "solver": {
    "cache" : { "use" : true, "save" : true },
    "decomposition": [4, 3, 3],
    "tolerance": 1e-9,
    "max_iterations": 19    
  },
  "report" : {
    "invasion_percolation": true,
    "display" : "saturation",
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075,
    "relative_permeability_sw_step": 0.1
  }
}
```
