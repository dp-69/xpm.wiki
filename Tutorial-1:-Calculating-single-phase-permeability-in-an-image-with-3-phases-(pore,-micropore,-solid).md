Here we show how to run xpm in single phase mode to calculate permeability on an image with 3 phases (pore, micropore, and solid). 
<img width="486" alt="Screenshot 2024-07-15 at 12 01 04" src="https://github.com/user-attachments/assets/e8694cbd-0e0e-4cb5-a618-7b4a046122ce">

1. Navigate to the xpm image directory /xpm/build/Release/bin/images on your system. Here we must first uncompress the image we will use in this tutorial `tar -xf Est_3phase250cubed4micron.tar.gz`. We can also view the image characteristics with `cat Est_3phase250cubed4micron.txt` in linux or `type Est_3phase250cubed4micron.txt` in windows cmd. It is very important to note that in this image the pores (voids) are labelled with the value 0. The image is also an 8-bit raw format. These are mandatory in all xpm runs and all images must conform to this standard. Furthermore, we note that there are only 3 unique values in the image corresponding to the values of pore, micropore, and solid. The image must not contain any other values. 

```txt
Size: 250 250 250
res 4 mum
pore=0
solid=2
micropores=1
```

1. Navigate to the xpm directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/files/tutorials/tutorial1` on your system. Here you will see a file called config_tutorial1.json. This is the config file we will use for running this simulation. 

2. Open the config file in your favourite text editor. `vi config_tutorial1.json` in linux or `notepad config_tutorial1.json` in windows. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the json config file. 
```json
{
  "image": {
    "path" : "../../images/Est_3phase250cubed4micron",
    "size" : [250, 250, 250],
    "resolution": 4e-6,
    "phase": {
      "void" : 0, 
      "solid" : 2
    }  
```

3. The next section is where we define information about the microporous phase(s). In this case there is only one microporous phase and its value is 1. Here we also assign its porosity and permeability in mD.
```json
 "darcy": [
    { "value": 1, "poro": 0.419, "perm": 9.861493}
  ],
```

4. The next section is where we define the solver settings. If we are running the simulation multiple times, we can choose to use the cached values and save the values to use in the future. We also set the decomposition across multiple CPUs. In this example we are using a machine that has 24 CPUs. Make sure that the product of the three numbers equals the number of CPUs on your machine! 
```json
"solver" : {
    "decomposition": [4, 3, 2]
  },
```
5. The last section is where we set the display settings. Here we want to display pressure. 
```json
"report" : {
    "display" : "pressure"
  }
}
```

6. Save any changes you have made `ESC :wq` in linux or just save and quit in notepad. 

7. Navigate to the location of the xpm executable and run xpm as an administrator. `./xpm files/tutorials/tutorial1/config_tutorial1.json` in linux or `xpm files/tutorials/tutorial1/config_tutorial1.json` in windows. You will see that first it runs PNM extract, followed by the multi-scale permeability solver:
```
=========== pnextract end ===========
network
  nodes: 1,539
  throats: 1,250
  (connected)
  isolated 1366 nodes
  inlet perm: 0.217393 mD
  outlet perm: 0.217310 mD
  residual: 4.126e-07, iterations: 9

image
  total: 15,625,000
  void:  1,283,635
  solid: 4,498,372
  darcy: 9,842,993
  total porosity: 34.61%

connectivity (isolated components)... done
  eff. porosity: 34.51%
  macro: 1,536
  darcy: 9,824,793

matrix
  decompose 24 (4, 3, 2) procs... done
  input build [32-bit]... done
  input store [892 MB]... done
  solve hypre MPI... done 25s
  inlet perm: 22.086823 mD
  outlet perm: 22.053229 mD
  residual: 9.405e-07, iterations: 27

3D faces... done 0s
```
You should see something like this for the visualisation:
<img width="1392" alt="Screenshot 2024-07-10 at 14 34 21" src="https://github.com/dp-69/xpm/assets/42167513/590572d9-0a25-49b3-bccb-90e4b6c88305">


As we are not running a multiphase simulation, the Pc and Kr curves will be blank.



