*** Note: this tutorial is still a WIP.

Here we show how to run xpm in single phase mode to calculate permeability on an image with 3 phases (pore, micropore, and solid). 

1. Navigate to the xpm image directory /xpm/build/Release/bin/images on your system. Here we must first uncompress the image we will use in this tutorial `tar -xf Est_3phase250cubed4micron.raw.tar.gz`. We can also view the image characteristics with `cat Est_3phase250cubed4micron.txt`. It is very important to note that in this image the pores (voids) are labelled with the value 0. The image is also an 8-bit raw format. These are mandatory in all xpm runs and all images must conform to this standard. 

```
Size: 250 250 250
res 4 mum
pore=0
solid=2
micropores=1
```

1. Navigate to the xpm directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/tutorials/tutorial1` on your system. Here you will see a file called config_tutorial1.json. This is the config file we will use for running this simulation. 

2. Open the config file in your favourite text editor. `vi config_tutorial1.json`. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. 
```
{
  "image": {
    "path" : "../../images/Est_3phase250cubed4micron",
    "size" : [250, 250, 250],
    "resolution": 4e-6,
    "phase": {
      "void" : 0, /* void = 0 for pnextract */
      "solid" : 2
    }  
```
3. The second section is an optional multiplier for the macro pore space as pore network extraction generally under predicts absolute permeability. The default is set to 1, however, there are general trends in different types of samples. See XX et al for more information on setting these. 

```
 "macro": {
    "trans_multiplier" : 1
  },
```

4. The next section is where we define information about the microporous phase(s). In this case there is only one microporous phase and its value is 1. Here we also assign its porosity and permeability in mD.
```
 "darcy": [
    { "value": 1, "poro": 0.419, "perm": 9.861493}

  ],
```

5. The next section is where we define the solver settings. If we are running the simulation multiple times, we can choose to use the cached values and save the values to use in the future. We also set the decomposition across multiple CPUs. In this example we are using a machine that has 24 CPUs. Make sure that the product of the three numbers equals the number of CPUs on your machine! We also set a convergence tolerance and a maximum number of iterations. ***Dima can you add some explanation of aggressive and print?
```
"solver" : {
    "cache" : { "use" : true, "save" : true },
    "decomposition": [4, 3, 2], /* the product is a number of MPI processes */
    "tolerance" : 1e-9,
    "max_iterations" : 19,
    "aggressive_number_of_levels" : 0,
    "print_level" : 0
  },
```
6. The last section is where we set the display settings, save settings, and invasion percolation settings. As we are only calculating absolute permeability we want to display pressure and turn invasion percolation and occupancy images off. 
```
"report" : {
    "display" : "pressure", /* saturation | pressure | permeability | velem | phases */
    "invasion_percolation" : false, /* true */
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075, /* 0.05 */
    "relative_permeability_sw_step": 0.05 /* 0.075 */
  }
}
```


